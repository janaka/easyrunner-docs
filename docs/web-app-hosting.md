---
title: Web app hosting features
description: Everything EasyRunner does to turn a plain Ubuntu VPS into a hardened, HTTPS web host — server provisioning, CIS hardening, container-based app hosting, custom domains, HTTPS, encrypted secrets, and CI/CD.
---

# Web App Hosting

Everything EasyRunner does to turn a plain Ubuntu VPS into a hardened, HTTPS web host — and to keep your apps running on it.

!!! tip "The other building block"
    Putting AI agents inside your product? [AI agent sandboxes](ai-agent-sandbox.md) are where those agents — and everything they do at runtime — actually run. Early release.

<div class="grid cards" markdown>

-   #### Server Spin Up Automation

    ---

    Launch an Ubuntu 24.04 VPS/VM in _your_ cloud provider account with a single `er server create` command. Pick the server size and location; both are checked against the provider's live catalogue before anything is created.

    Servers EasyRunner creates are protected against accidental deletion. Only `er server delete` removes one.

    Current support for: Hetzner. More providers coming soon.


-   #### Configure a Server as a Web Host

    ---

    A single `er server init` command configures _your_ Ubuntu VPS/VM as a secure web host. It is safe to re-run: it only changes what is missing or wrong, so it also repairs a server.

    `er server upgrade` moves a server to the configuration shipped with a newer EasyRunner release. It shows the plan and asks before changing anything.

    The Caddy reverse proxy image is pinned by digest (an exact fingerprint of its contents), so a tampered image tag cannot reach your server.

-   #### CIS Level 1 Server Hardening OTB [Coming]

    ---

    Your Ubuntu server hardened to CIS Level 1 Server [benchmark](https://www.cisecurity.org/cis-benchmarks-overview) profile out-of-the-box.

    Involves 100s of configurations to provide a solid server security foundation.


-   #### Container Based App Hosting

    ---

    Your applications run in containers. Podman is the container runtime.

-   #### Intrusion Prevention. OOTB

    ---

    Fail2Ban installed and configured OOTB.

    Ability to add your own policies (coming)


-   #### Private Mesh VPN + SSH Lockdown

    ---

    Build a WireGuard mesh between your machine and your servers with `er mesh`, then lock SSH down to that private network so port 22 is no longer exposed to the public internet. A dead-man's switch guards against accidental lockout.

    Each tunnel carries a pre-shared key, which makes it post-quantum resistant: traffic recorded today cannot be decrypted by a future quantum computer.


-   #### Application Security Scanning

    ---

    Scan your deployed apps for information-disclosure vulnerabilities with a single `er server security-scan` command.


-   #### CI/CD - Deploy Easily

    ---

    Multiple deploy flows to securely ship your application.

    Flow A: trigger from the CLI and build the image on the web host.

    Flow B: deploy a pre-built image from a container registry such as GHCR (private images supported).

    Redeploys are selective: only the services whose image, configuration, or secrets changed are restarted. Shipping a new app version does not restart your database.

    Git push trigger (coming). Git push + GitHub Action build (coming).


-   #### Host Multiple Apps on a Single Server

    ---

    Gives you the option the host multiple apps on a large server.

-   #### Custom domains + HTTPS always

    ---

    Give each public service its own custom domain — an app can route several at once. HTTPS is the default and configured automatically. TLS certs issued by Let's Encrypt and automatically renewed.


-   #### Manage Multiple Web Host Servers

    ---

    Give you the option to host each app on a smaller server or spread your apps across servers as you wish.


-   #### Apps can be composed of several services

    ---

    Define your application's composition using as a Docker compose file. You can define your UI and public API containers as public. Internal service containers will be on the internal network only.


-   #### Encrypted App Secrets

    ---

    Store per-app secrets in EasyRunner's encrypted vault with `er app secret`. Each service receives only the secrets it declares, at deploy time, and the values stay out of your repo and Compose files.


-   #### Built-in Health Checks

    ---

    `er doctor` checks your local setup and `er server doctor` runs pass/fail diagnostics on a web host (container runtime, reverse proxy, firewall, connectivity) with remediation hints. `er server status` shows live runtime state, and missing CLI prerequisites install with `er doctor --fix`.


-   #### Predictable Cost

    ---

    You pick your cloud provider and server product hence know your where your cost is capped.


-   #### No Lock-in

    ---

    The freedom to switch cloud server provider. As easy as launching a server with the new provider. Run `er server init` and `er app deploy`. Finally cut over your DNS.

    Don't want to use EasyRunner any longer. No problem, you can still manually manage your servers.


-   #### Integrations

    ---

    Github: for automated secure CI/CD setup

    Hetzner: for automated server provisioning

    CloudFlare: for secure DNS record setup

</div>