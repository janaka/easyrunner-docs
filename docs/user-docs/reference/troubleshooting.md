# Troubleshooting

Start with the command closest to the failing layer.

```text
Install/setup -> license/link -> SSH/server init -> DNS/HTTPS -> deploy -> runtime
```

## Install

??? question "`er` command not found"
    Check Homebrew installed the formula and that your shell can see Homebrew's bin directory:

    ```bash
    brew list | grep easyrunner
    er --help
    ```

??? question "Formula not found"
    Check the tap:

    ```bash
    brew tap | grep easyrunner
    ```

## License

??? question "No valid license"
    Install and validate the license:

    ```bash
    er license install ~/Downloads/easyrunner-license.jwt
    er license status
    er license validate
    ```

## Links

??? question "GitHub deploy-key setup fails"
    Check GitHub link status and confirm the app uses an SSH repo URL:

    ```bash
    er link github --status
    er app show-details my-app my-server
    ```

??? question "Cloudflare did not create DNS"
    Check the Cloudflare link, token scopes, and whether the domain belongs to that account:

    ```bash
    er link cloudflare production --status
    er link doctor
    ```

## SSH and Server Init

??? question "EasyRunner cannot connect to the server"
    Check that the server is reachable and the EasyRunner public key is authorized:

    ```bash
    er server show-ssh-key my-server
    er server ssh-connect-test my-server --username root
    ```

??? question "`er server init` or `er server create` says `--role` is missing"
    `--role` is required and has no default. For a server that hosts web apps:

    ```bash
    er server create my-server hetzner --role webapphost
    er server init my-server --username root --role webapphost
    ```

    `init` must use the same role `create` was given.

??? question "`er server init` refuses and points at `er server upgrade`"
    The server was set up by a different EasyRunner release. `init` only repairs a server against the configuration it already has. Preview and apply the newer configuration with:

    ```bash
    er server upgrade my-server --dry-run
    er server upgrade my-server
    ```

??? question "Server health checks fail"
    Re-run the diagnostics and inspect server logs:

    ```bash
    er server doctor my-server
    er server logs my-server --lines 200
    ```

    To repair a failing check, re-run `er server init my-server --role webapphost`. It only changes what is missing or wrong.

## DNS and HTTPS

??? question "The app domain does not resolve"
    Confirm the DNS `A` record points at the web host IP:

    ```bash
    er app show-details my-app my-server
    er server list
    ```

??? question "HTTPS certificate fails"
    Make sure DNS is correct before deploy and ports `80` and `443` are open. Then check Caddy logs:

    ```bash
    er server logs my-server --lines 200
    ```

## Deploy Flow

??? question "Flow A build fails"
    Check that the repo has a Dockerfile or Containerfile and `.easyrunner/docker-compose-app.yaml`. Then review deploy output and app logs.

??? question "Flow B uses old Compose-format settings"
    Re-store the Compose-format file and deploy again:

    ```bash
    er app update-details my-app my-server --compose-file ./docker-compose.yaml
    er app deploy my-app my-server
    ```

??? question "Private registry pull fails"
    For GHCR, check reserved secrets and PAT scope:

    ```bash
    er app secret list my-app
    er app secret set my-app EASYRUNNER_GHCR_USERNAME
    er app secret set my-app EASYRUNNER_GHCR_PAT
    ```

??? question "App lost its secrets or fails to start after upgrading to v0.75"
    From v0.75, a service only receives the app secrets it **declares**. Check the deploy output for a "no service declares it" warning, then add a value-less `environment:` entry for each secret under every service that needs it:

    ```yaml
    services:
      web:
        environment:
          DATABASE_URL:
    ```

    Redeploy afterwards. For Flow B, re-run `er app update-details --compose-file ...` first. See [Declare Secrets per Service](../apps/secrets.md#declare-secrets-per-service).

??? question "A service did not restart on redeploy"
    That is expected when nothing about it changed. A redeploy only restarts services whose image, configuration, or declared secrets changed. To restart everything, run `er app restart my-app my-server`. See [What Restarts on Redeploy](../apps/operations.md#what-restarts-on-redeploy).

## Runtime

??? question "App is deployed but not responding"
    Check app status, logs, and the internal port label:

    ```bash
    er app status my-app my-server
    er app logs my-app my-server --lines 200
    ```

    `er app status` reports **readiness**: if it shows `not listening`, the
    container is running but nothing is bound to its `service.port` — usually a
    port mismatch or the process failed to start. Confirm
    `xyz.easyrunner.service.port` matches the port your app listens on inside the
    container, then check the logs for a startup error.

## Mesh / Secure Access

??? question "`wireguard-tools` is missing"
    Check and install CLI prerequisites:

    ```bash
    er doctor
    er doctor --fix
    ```

??? question "Mesh interface is down after a reboot or sleep"
    macOS does not persist the WireGuard interface across reboots or sleep/wake cycles. The mesh is intentionally not auto-restored after those events, so run `er mesh up` manually when you need it again:

    ```bash
    er mesh up
    er mesh doctor
    ```

??? question "`er mesh doctor` reports no pre-shared key"
    The server was joined to the mesh before pre-shared keys existed. Give its tunnel one in place (the tunnel stays up, and it is safe on a locked server):

    ```bash
    er mesh rotate-psk my-server
    ```

    If the server already has a key and the check still fails, the local interface was brought up by an older CLI version. Bring it up again with the current one:

    ```bash
    er mesh down
    er mesh up
    ```

    See [Post-Quantum Resistance](../servers/mesh.md#post-quantum-resistance).

??? question "A peer handshake is stale or a locked server is unreachable"
    Diagnose the mesh, then confirm UDP `51820` is open in the cloud-provider firewall:

    ```bash
    er mesh doctor
    er mesh status
    ```

    Re-running `er mesh join my-server` reconciles the server config and firewall rules. If a locked server's tunnel is fully broken, the lock's dead-man's switch re-opens public SSH automatically; see [Secure Access with the Mesh VPN](../servers/mesh.md#if-the-tunnel-breaks-while-locked) for out-of-band recovery.
