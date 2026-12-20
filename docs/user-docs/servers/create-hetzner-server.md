# Create a Hetzner Server with EasyRunner

Use `er server create` when you want EasyRunner to provision the server for you.

## Prerequisites

- EasyRunner installed and set up
- License installed
- Hetzner Cloud account and project
- Hetzner API token

## Link Hetzner

```bash
er link hetzner default --api-key <hetzner-api-token>
er link hetzner default --status
```

## Create the Server

```bash
er server create my-server hetzner --role webapphost
```

`--role` is required and has no default. Use `webapphost` for a server that hosts web apps. For AI agent sandboxes, see [Set Up a Sandbox Host](sandbox-host.md). See [server roles](../concepts/server-provisioning.md#what-initialization-does).

This creates an Ubuntu 24.04 server, a cloud firewall, and an SSH key in your Hetzner project, then registers the server in EasyRunner.

!!! note "Current command status"
    In current CLI help, `er server create` may be marked legacy while server provisioning is being refined. It is still the implemented EasyRunner-created Hetzner path documented here.

### Choose the Size, Location, and Project

| Option | What it does | Default |
| --- | --- | --- |
| `--type` | Hetzner server type (the machine size), for example `cx23`, `cpx21`, or `cax11` (ARM). | `cx23` (2 vCPU, 4 GB RAM) for a `webapphost` |
| `--location` | Hetzner location (data centre), for example `fsn1`, `nbg1`, `hel1`, `ash`, `hil`, `sin`. | `fsn1` |
| `--link` | Which linked Hetzner project to create the server in. This is the name you used with `er link hetzner <name>`. | `default` |

```bash
er server create my-server hetzner --role webapphost \
  --type cpx21 --location hel1 --link production
```

!!! tip "Checked before anything is created"
    EasyRunner checks `--type` and `--location` against Hetzner's live catalogue first, including whether that server type is offered in that location. A typo or an unavailable combination fails up front instead of leaving a half-built server.

EasyRunner remembers which link a server was created through, so later commands such as `er server delete` use the same Hetzner project without you repeating `--link`.

## Initialize It

```bash
er server init my-server --username root --role webapphost
er server doctor my-server
```

After initialization, continue with [Add an App](../apps/add-app.md).

## Delete the Server

```bash
er server delete my-server hetzner
```

!!! danger "This destroys the server"
    `er server delete` removes the server and its cloud resources from your Hetzner project. Anything stored only on that server is gone.

Servers created by EasyRunner are **protected against accidental deletion**. Hetzner's delete and rebuild protection is switched on for them, and no other EasyRunner command (including `er mesh join` and `er mesh leave`, which update the cloud firewall) will ever replace, resize, or destroy the server. `er server delete` is the only command that lifts the protection.

If the server was already deleted by hand in the Hetzner console, run `er server delete my-server hetzner --refresh` to bring EasyRunner's record back in line.
