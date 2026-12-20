# Set Up a Sandbox Host

A **sandbox host** is a server that runs [AI agent sandboxes](../../ai-agent-sandbox.md). Each agent session gets its own isolated container on that server, away from your web apps.

It is a second server **role**, next to the `webapphost` role used for web apps. You create and initialize it with the same commands, using `--role sandboxhost`.

## How It Fits Together

Three terms are used throughout this page:

| Term | Meaning |
| --- | --- |
| **Sandbox** | One isolated container running one agent process, for one session. |
| **Daemon** | A small EasyRunner service on the sandbox host. It starts, stops, and watches the sandboxes. |
| **Consumer** | Your application: the thing that asks for sandboxes and talks to the agents inside them. |

```mermaid
flowchart LR
    consumer["Consumer<br/>(your application)"]
    subgraph host["Sandbox host (your server)"]
        daemon["Daemon"]
        s1["Sandbox"]
        s2["Sandbox"]
    end
    daemon -- "dials out over WebSocket" --> consumer
    daemon --> s1
    daemon --> s2
```

The daemon **dials out** to the consumer. Nothing on the sandbox host listens for connections from the internet.

!!! info "What a sandbox host is not"
    A sandbox host has no public web ports (80 and 443 stay closed), runs no Caddy reverse proxy, and refuses `er app deploy`. Host your web apps on a separate `webapphost` server.

## Prerequisites

- EasyRunner installed and set up, with a license installed.
- A GitHub account that has been given read access to the EasyRunner sandbox images. They are private images on the GitHub Container Registry (GHCR).
- A consumer application ready to accept the daemon's connection.
- For `er server create`: a [linked Hetzner project](../setup/integrations.md#hetzner).

## 1. Link the Image Pull Credential

EasyRunner needs a credential to download the private sandbox images onto your server. Link it once, on the machine you run `er` from:

```bash
er link ghcr --username <github-user>   # (1)!
er link ghcr --status                   # (2)!
```

1. Prompts for the token with hidden input, or reads it from stdin. The token is never a command-line flag, so it stays out of your shell history.
2. Checks the stored token with GitHub.

The token must be a **classic** GitHub personal access token with **only** the `read:packages` scope. GHCR does not accept fine-grained tokens.

!!! warning "Keep this token to yourself"
    A `read:packages` token can read every package its GitHub user can read. Do not link a personal token on a machine you share with someone else.

The token is stored in EasyRunner's encrypted vault. During a pull it is placed on the server in a short-lived file that is deleted straight afterwards, whether the pull worked or not. Nothing is left on the server.

## 2. Create and Initialize the Server

=== "New Hetzner server"

    ```bash
    er server create my-sandbox hetzner --role sandboxhost         # (1)!
    er server init my-sandbox --username root --role sandboxhost   # (2)!
    ```

    1. Defaults to Hetzner type `cx33` (4 vCPU, 8 GB RAM). The cloud firewall allows SSH only; 80 and 443 stay closed.
    2. Installs Podman, the firewall policy, and the pinned sandbox images.

    ARM servers work too, and are cheaper per vCPU. Add `--type cax21` for the ARM equivalent of the default. ARM types are offered in fewer Hetzner locations.

=== "Existing Ubuntu server"

    ```bash
    er server add my-sandbox <server-ip>
    er server show-ssh-key my-sandbox
    er server init my-sandbox --username root --role sandboxhost
    ```

    Authorize the printed public key on the server before running `init`, as described in [Add an Existing Server](add-existing-server.md).

After `init`, the server is **not linked** yet. `init` succeeds and `er server doctor` passes, both with a warning:

```text
⚠ service-sandbox-host-daemon  not linked: missing consumerUrl, consumerSecret — run `er sandbox link` first
```

That is expected. The daemon is only installed once it knows which consumer to connect to.

!!! note "A role is permanent"
    A server cannot change role after it is initialized. A `webapphost` cannot become a `sandboxhost`, or the other way round.

## 3. Link the Host to Your Consumer

```bash
er sandbox link my-sandbox --url wss://app.example.com/sandbox-host-gateway
```

This does three things:

1. Records the consumer's WebSocket URL for this server.
2. Creates a secret for this host and stores it in the vault. **The secret is never shown.**
3. Applies the change, so the daemon is installed and started.

It then prints one line for your consumer's configuration:

```text
my-sandbox=sha256:9f2c41d07a…e81b
```

That line is a **fingerprint** of the host's secret, not the secret itself. Your consumer uses it to check that a connecting host is genuine, but the line cannot be used to connect. So your consumer's configuration never holds a working credential. Add the line to your consumer's configuration and restart it.

!!! info "URL rules"
    The URL must use `wss://` (encrypted WebSocket) on the default port 443. The sandbox host's outbound firewall only allows DNS, 80, and 443, so a consumer on another port is blocked. The one exception is a [consumer on your own machine](#consumer-on-your-own-machine).

### Is It Connected?

After applying, `er sandbox link` waits about 20 seconds and reports what the daemon says:

```text
✔ The daemon is connected to wss://app.example.com/sandbox-host-gateway.
```

A "not connected" result straight after linking is normal: your consumer has not been given the fingerprint line yet, or is not running. The daemon keeps retrying on its own, so nothing needs re-running once the consumer is ready.

Check again at any time:

```bash
er server doctor my-sandbox   # (1)!
er server status my-sandbox   # (2)!
```

1. Includes a `sandbox-host-daemon-connected` check, with the daemon's reason when it is not connected.
2. Shows a *Sandbox-host daemon* panel: connected, not connected, not yet known, or not linked.

### Manage the Link

| Task | Command |
| --- | --- |
| Print the fingerprint line again (changes nothing) | `er sandbox link <server> --show` |
| Point the host at a new URL (keeps the same secret) | `er sandbox link <server> --url <new-url>` |
| Replace the host's secret and print the new line | `er sandbox link <server> --rotate-secret` |
| Record a change without applying it yet | add `--no-apply`, then run `er server init <server> --role sandboxhost` later |

Each host has its own secret. Adding, removing, or rotating one host never affects another. After `--rotate-secret`, the host is rejected until your consumer has the new line.

One sandbox host connects to one consumer.

### Consumer on Your Own Machine

For a consumer running on the machine you run `er` from (for example during development), there is no public hostname or TLS certificate. Use the [mesh VPN](mesh.md) instead:

```bash
er mesh join my-sandbox
er sandbox link my-sandbox --url ws://localhost:3000/sandbox-host-gateway
```

`localhost` here means "this machine". EasyRunner records your machine's mesh IP in its place, and the server dials that. Any port works over the mesh, and WireGuard encrypts the connection.

Two things to check: the mesh must be up (`er mesh up`), and your consumer must listen on the mesh IP, not only on `localhost`.

## 4. Give the Agents a Credential

An agent needs a credential for its model provider. If your consumer sends one with each session, you can skip this step. If it does not, set a fallback on the host:

```bash
er sandbox secret set my-sandbox CLAUDE_CODE_OAUTH_TOKEN   # (1)!
er sandbox secret list my-sandbox                          # (2)!
er sandbox secret delete my-sandbox CLAUDE_CODE_OAUTH_TOKEN
```

1. Prompts for the value with hidden input. `--value-file <path>` (or `-` for stdin) works too, as with `er app secret set`.
2. Shows names only, never values.

Any variable name works. For Claude, use `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`; if both are set, the OAuth token is used. Names starting `ER_SANDBOX_HOST_` are reserved for EasyRunner.

`set` and `delete` apply straight away and restart the daemon. Sandboxes that are already running keep running and are picked up again by the restarted daemon.

!!! danger "A secret set here is shared by every session on the host"
    Every session on the host runs on this credential, whoever started it, and is billed to its owner. That suits a host only you use. It is the wrong choice for a host serving your customers; there, have your consumer send a credential per session.

## Limits and Behaviour

- **Up to 4 sandboxes** run at once on a host by default.
- **Restarts are gentle.** When the daemon stops or restarts, its sandboxes keep running and are picked up again afterwards.
- **Images are pinned by digest**, like Caddy on a web host: every sandbox host runs exactly the image contents that shipped with your EasyRunner release. New pins arrive with a new release and are applied by [`er server upgrade`](operations.md#upgrade-a-server).
- **Images are only pulled while you run `er`.** The server never downloads images on its own.
- **The daemon is locked down**: read-only filesystem, no Linux capabilities, no published ports. It does hold access to the server's container runtime, so treat the host's secret like a login to that server.

## Troubleshooting

??? question "`init` or `upgrade` stops and names `er link ghcr`"
    The server needs a sandbox image and no pull credential is linked. Run `er link ghcr --username <github-user>`, then retry.

??? question "The registry refused the pull"
    The token expired or was revoked, or that GitHub user cannot read the image. Start with `er link ghcr --status`.

??? question "The daemon is not connected"
    Run `er server doctor my-sandbox` and read the reason on the `sandbox-host-daemon-connected` row.

    | Reason | Usual cause |
    | --- | --- |
    | Connection refused | The consumer is not running, or the host and port in the URL are wrong. |
    | The gateway rejected this host's secret | The consumer does not have this host's fingerprint line. Print it with `er sandbox link my-sandbox --show`. |

??? question "A session is refused with `no Claude credential`"
    The consumer sent no credential and the host has no fallback. Set one with `er sandbox secret set` ([step 4](#4-give-the-agents-a-credential)).

??? question "`init` says the configuration changed"
    This can happen the first time after upgrading the CLI. Run `er server upgrade my-sandbox` once.
