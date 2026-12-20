# Initialize a Web Host

After a server is created or registered, initialize it with EasyRunner.

```bash
er server init my-server --username root --role webapphost
```

`--role` is required and has no default. `webapphost` is the role for hosting web apps. If the server was made with `er server create`, use the same role you gave `create`. A server's role cannot be changed after initialization. See [server roles](../concepts/server-provisioning.md#what-initialization-does).

## What Initialization Prepares

- Dedicated EasyRunner operational user
- Podman container runtime
- Caddy reverse proxy with automatic HTTPS routing
- OS firewall rules
- Systemd user services for app lifecycle
- Supporting network configuration for app containers

!!! success "The Caddy image is pinned by digest"
    A container image **tag** like `caddy:2-alpine` is a label the registry can point at different contents over time. A **digest** is a fingerprint of the exact image contents. EasyRunner installs Caddy by digest, so every server runs exactly the image that shipped with your EasyRunner release, and a hijacked or tampered tag cannot reach your server. New pins arrive with new EasyRunner releases and are applied by [`er server upgrade`](operations.md#upgrade-a-server).

## Safe to Re-Run

`er server init` checks each part of the server before touching it and only changes what is missing or wrong. Running it again on a healthy server changes nothing, so it doubles as a **repair** command.

`init` repairs a server against the configuration it was set up with. It does not move the server to a newer configuration: if the server was set up by a different EasyRunner release, `init` stops and points you at [`er server upgrade`](operations.md#upgrade-a-server). A failed `init` exits with a non-zero status, so scripts can detect it.

## Check the Setup

```bash
er server doctor my-server
```

`er server doctor` runs health-check diagnostics on the web host (Podman, Caddy, the EasyRunner user, firewall rules, and more) and reports pass/fail for each. To repair a failing check, re-run `er server init` with the same role. (`er server doctor --fix` is accepted, but no server check has an automatic fix yet.)

If checks fail, verify SSH first:

```bash
er server ssh-connect-test my-server --username root
```

## Shared Lifecycle

```text
er server create ─┐
                  ├── er server init ── er app add ── er app deploy
er server add ────┘
```

Both provisioning paths become the same EasyRunner web-host lifecycle after initialization.
