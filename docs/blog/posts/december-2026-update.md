---
title: EasyRunner December 2026 Update
date: 2026-12-20
authors:
  - janaka
categories:
  - News
tags:
  - progress-update
  - security
  - ai-agents
slug: update-december-2026
---
Progress update covering everything since the July post. A big refactor of how servers get set up, the first release of AI agent sandboxes, per-service secrets, smarter redeploys, a post-quantum resistant mesh and more.
<!-- more -->
I've been quiet since the [July update](july-2026-update.md), so this one covers a long stretch. Sorry about the gap. It doesn't mean zero progress, quite the opposite. Two big pieces of work ate the time: a ground-up refactor of how EasyRunner sets up a server, and the first release of AI agent sandboxes, which is built on top of that refactor. Neither was the kind of thing I could ship in small visible pieces, so there were no releases at all for about seven weeks from early August.

If the July update was about **containment**, this one is about **foundations**. Twenty-nine releases went out, v0.58 to v0.75. Here's what's worth knowing about.

!!! warning "Two breaking changes"

    - **`--role` is now required** on `er server create` and `er server init`. Use `--role webapphost` for a server that hosts web apps.
    - **App secrets must be declared in your compose file.** An app that doesn't declare its secrets loses them on its next deploy. See [Security](#security) below for the fix.

## Servers now have roles

A server now has a **role** that says what it's for. `webapphost` is what EasyRunner has always set up. `sandboxhost` is new, see the next section. A server can't change role once it's initialised, so there's no default and EasyRunner never guesses. That's where the `--role` breaking change comes from.

Getting there meant rebuilding how servers get set up, which was most of the seven quiet weeks.

- **One description of a correct server** — `er server init` used to be a long list of install steps, and `er server doctor` was a separate list of checks I had to keep in step with it by hand. They drifted, and a few of the bugs in the July update were exactly that. Both lists are gone. Each role is now described once, in a declarative config: these packages, these files, these firewall rules. `init`, `doctor` and the new `upgrade` all read that same description. Mostly invisible, but everything below falls out of it.

- **`init` is safe to re-run and it repairs** — Every step checks the server before touching it and skips anything that's already right. Re-run it on a healthy server and nothing changes. Run it on a server where something got knocked out of place and it puts that one thing back. This replaces the one-off repair commands, so `er server reapply-fail2ban` from the last update is gone.

- **`er server upgrade`** — `init` repairs a server against the config it was set up with. `upgrade` moves it to the config that ships with a newer EasyRunner. It shows you the plan and asks before changing anything, and `--dry-run` stops at the plan. It's cautious about clean-up: it only removes things EasyRunner installed itself and that nobody has edited since. Anything that was on the server before EasyRunner is never touched.

- **`er server list` shows where each server stands** — New columns for the role, the cloud account it was created through, whether an upgrade is available, and when `init` last ran.

## AI agent sandboxes, first release

This is what the roles work was for. I wrote up [why agents need somewhere isolated to run](../../ai-agent-sandbox.md) back in September, before any of it existed. A sandbox host is a server you own that runs AI agent sessions, each in its own container, away from your web apps. You set one up the same way as a web host:

```bash
er server create my-sandbox hetzner --role sandboxhost
er server init my-sandbox --username root --role sandboxhost
er sandbox link my-sandbox --url wss://app.example.com/sandbox-host-gateway
```

There's a full guide: [Set Up a Sandbox Host](../../user-docs/servers/sandbox-host.md). The bits worth knowing:

- **The host dials out, nothing dials in** — A small daemon on the sandbox host connects out to your application over a WebSocket. The host has no public web ports at all. 80 and 443 are closed on the server and on the Hetzner cloud firewall, and `er server doctor` fails if it can't prove that.

- **Your app never holds a working credential for the host** — `er sandbox link` creates a secret for the host and never shows it to you. What you get is a fingerprint of it to paste into your app's config. Your app can check a connecting host against the fingerprint, but the fingerprint can't be used to connect. Each host has its own, so rotating one doesn't touch the others.

- **One container per session** — You can restart the agent inside its sandbox, or throw the sandbox away and rebuild a clean one while the conversation carries on. If the daemon restarts, running sandboxes keep running and get picked up again.

- **You can tell if it's actually connected** — Running isn't the same as connected. `er server doctor` and `er server status` report the real state, with the daemon's own reason when it isn't.

- **Local dev works over the mesh** — If your app runs on your own machine there's no public hostname to point at. Join the sandbox host to the mesh and link it to `ws://localhost:<port>/...`.

- **The images are pinned and private** — Pinned by digest like Caddy (see Security below). They're private, so there's a new `er link ghcr` to store a pull credential.

It's an early release, so to be clear about what it doesn't do yet: a sandbox is a container today. The sandbox itself isn't tied to any one agent. The agent plugs in through a provider, and the only provider so far is the one for Claude Code CLI, because that's what I run in it myself. Still to come are providers for other agents (Codex CLI and your own), a stronger microVM boundary, snapshots and forking, a time limit on runs, egress allowed per destination, secrets the model can't read, CPU/memory/disk budgets per sandbox, and an audit trail of what each sandbox ran and reached. The [sandbox page](../../ai-agent-sandbox.md#where-this-is-today) keeps the current list. If you're putting agents into a product now, I'm still looking for [design partners](../../ai-agent-sandbox.md#want-to-be-a-design-partner).

## Security

- **Secrets only go to the services that ask for them** — Until v0.75 every app secret was injected into every container in the app. So your database password was sitting in your web container's environment whether it needed it or not. Not great, and exactly the kind of thing the July incident made me care about. Now a service only gets a secret if it declares it, using the normal compose convention of an `environment:` entry with no value:

    ```yaml
    services:
      web:
        environment:
          NODE_ENV: production   # plain value
          DATABASE_URL:          # no value = filled from the app secret
      db:
        environment:
          POSTGRES_PASSWORD:     # only db gets this one
    ```

    A secret that no service declares isn't injected anywhere and the deploy prints a warning naming it, which also catches typos. **This is the breaking one.** To migrate, add a value-less entry for each secret under every service that needs it, then redeploy. For Flow B apps, re-run `er app update-details --compose-file ...` first. More in [App Secrets](../../user-docs/apps/secrets.md#declare-secrets-per-service).

- **Caddy is pinned by image digest** — A tag like `caddy:2-alpine` is just a label the registry can point at different contents over time. A digest is a fingerprint of the exact contents. EasyRunner now installs Caddy by digest, so every server runs the image that shipped with your release and a hijacked tag can't reach your server. Caddy sits in front of every request to every app, so it got pinned first. Worth saying: a digest proves you got the bytes you asked for, not that those bytes were good in the first place. Image signing is the follow-up.

- **Post-quantum resistant mesh** — WireGuard's key exchange could in theory be broken by a future quantum computer, which means someone recording your mesh traffic today could decrypt it later. A pre-shared key on each tunnel closes that gap. Servers joined from v0.74 get one automatically. For servers joined earlier, `er mesh doctor` flags them and `er mesh rotate-psk <server>` adds a key without taking the tunnel down. It's safe on a server with SSH locked to the mesh: if the new key doesn't work, the server reverts by itself.

- **See which servers have SSH locked** — `er mesh status` has an SSH locked column, and `er mesh doctor` warns about any server whose SSH is still reachable on its public IP.

- **A live server can only be destroyed by `er server delete`** — Infrastructure tools will happily replace a server to reconcile a small difference, and replace means destroy. I didn't want any EasyRunner command to be able to do that by accident. So there are now three layers: Hetzner's own delete and rebuild protection is switched on, the server is marked protected in the provisioning state, and any update that would replace or delete a server is refused before it runs. `er mesh join` and `leave` still update the cloud firewall but can't resize or replace the server while doing it.

## Deploys and everything else

- **A redeploy only restarts what changed** — Shipping a new version of your web service used to bounce everything in the app, database and cache included. Now a running service only restarts if its image, its config or one of its declared secrets changed. Images are compared by their actual contents, so moving tags like `:latest` work properly. The deploy output tells you what happened:

    ```text
       ⏸  db: unchanged, left running
       🔄 web: image changed, restarted
       🔄 worker: restarted because web restarted
    ```

    Services that depend on a restarted one restart with it. The first deploy after upgrading restarts everything once.

- **A failed deploy now says so** — I found this one while testing the above. A Flow A deploy with a rejected repo URL printed "deployed successfully" and exited 0. Embarrassing. `er app deploy` now fails loudly and exits non-zero. If you deploy from CI, this is the fix that matters.

- **Pick the size, location and project for Hetzner servers** — `er server create` takes `--type` (e.g. `cx23`, `cpx21`, or ARM like `cax11`), `--location`, and `--link` to choose which linked Hetzner project to use. They're checked against Hetzner's live catalogue before anything is created, so a typo fails up front instead of leaving a half-built server.

- **Smaller things worth knowing** — The `worker` service type is retired. It never behaved differently from `internal`, so use `internal` for background workers. `er app start` now only starts stopped services and never restarts a running one, use `er app restart` to bounce everything. Sensitive commands on macOS fall back to your device password when Touch ID is locked out, instead of refusing. Flow B apps read their domains from the stored compose file rather than the repo. Podman is held below version 5 until I've tested against it. And `er server doctor` reports IPv6 exposure as a warning, since the host firewall policy is still IPv4-only.

- **Docs are up to date** — The [user docs](../../user-docs/index.md) cover everything above, including the new sandbox host guide.

!!! info "Upgrading from the July releases"

    1. Add `--role webapphost` to any script that calls `er server create` or `er server init`.
    2. Run `er server upgrade <server>` once per server. Use `--dry-run` first to see the plan.
    3. Declare your app secrets in each app's compose file, then redeploy.
    4. If you use the mesh, run `er mesh doctor` and then `er mesh rotate-psk <server>` for any server it flags.

One thing that didn't make it: the July update said narrowing an app's outbound traffic to a named set of destinations was next. It's still next. The refactor and the sandbox work took the time.

The main story this time is foundations. Rebuilding server setup wasn't much to look at from the outside, but it's what made a second kind of server possible, and it's why `init` can now repair a server instead of just installing onto one. I'm aiming to get back to more regular updates from here.

We're still in alpha testing. If you'd like to get involved, drop me a line at [janaka@easyrunner.xyz](mailto:janaka@easyrunner.xyz) or follow me on Twitter/X @janaka_a.
