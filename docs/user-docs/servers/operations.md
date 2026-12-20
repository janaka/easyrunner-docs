# Server Operations

These commands help inspect and operate an EasyRunner web host.

## List and Details

```bash
er server list
er server update-details my-server --description "Production web host"
```

`er server list` shows one row per server:

| Column | Meaning |
| --- | --- |
| Role | What the server is for, for example `webapphost`. |
| Cloud link | The linked cloud account the server was created through (for servers made with `er server create`). |
| Config | `current`, or `upgrade available` when a newer EasyRunner release ships a newer server configuration. See [Upgrade a Server](#upgrade-a-server). |
| Last init | When `er server init` last ran, in UTC. `—` means EasyRunner has not initialized this server. |
| Apps Count | Number of apps registered on the server. |

## Health and Status

```bash
er server doctor my-server   # (1)!
er server status my-server   # (2)!
```

1. Runs pass/fail health diagnostics across the host stack (Podman, Caddy, the EasyRunner user, firewall rules, connectivity). To repair a failing check, re-run `er server init <name> --role webapphost`. `--fix` is accepted, but no server check has an automatic fix yet.
2. Shows a read-only snapshot of runtime state — see the fields below.

`er server doctor` answers "is this web host healthy?" and exits non-zero when a check fails. `er server status` answers "what is this web host doing right now?" and never fails on observed state.

`er server status` samples live resource use from the host and reports:

| Section | Fields |
| --- | --- |
| System | Uptime, load average, **CPU %**, memory free/total, disk free/total, **disk I/O** (read/write throughput), mesh IP. |
| Per app | Deployment state (running / stopped / not deployed), **readiness** (is the web service listening on its `service.port`?), and **per-app CPU % and memory** aggregated across the app's containers. |

!!! info "Readiness is a port-level check"
    Readiness reports whether *something is listening* on the web service's
    `xyz.easyrunner.service.port` inside the container — it catches "container up
    but nothing on the port". A listening port can still return errors, so this
    is not a full HTTP health check. Values: `listening`, `not listening`, or
    `readiness unknown` (no web port, or the probe could not run).

Any field shows `—` when its probe could not be read; the command still succeeds.

### Machine-readable output

Add `--json` to emit the full snapshot as JSON instead of the formatted view — useful for scripting, dashboards, or piping into `jq`:

```bash
er server status my-server --json
```

!!! note "Renamed from `er server verify`"
    Earlier releases used `er server verify`. It is now `er server doctor`, part of a unified diagnostics pattern shared by `er doctor`, `er server doctor`, `er link doctor`, and `er mesh doctor`.

## Upgrade a Server

A new EasyRunner release can ship a newer server configuration: newer package versions, changed config files, or a newer pinned Caddy image. `er server list` shows `upgrade available` in the **Config** column when that applies to a server.

```bash
er server upgrade my-server --dry-run   # (1)!
er server upgrade my-server             # (2)!
```

1. Shows the plan and exits without changing the server.
2. Shows the same plan, asks for confirmation, then applies it. Add `--yes` to skip the question.

`upgrade` always prints what it will change before it changes anything:

- **Packages** moved to the newest version the configuration allows.
- **Files and services** that changed.
- **Leftovers**: things EasyRunner installed earlier that the new configuration no longer needs.

!!! info "How leftovers are handled"
    EasyRunner only removes something it installed itself *and* that nobody has edited since. A file you edited is kept and named in the output. Anything that was on the server before EasyRunner is never touched. Leftover OS packages are only reported, unless you pass `--remove-packages`.

!!! tip "`init` repairs, `upgrade` moves forward"
    Use [`er server init`](initialize.md#safe-to-re-run) to repair a server against the configuration it already has. Use `er server upgrade` to move it to a newer one.

## Security Scan

```bash
er server security-scan my-server
```

Scans deployed apps for information-disclosure vulnerabilities. Use `--scan-all-apps`, or target a specific app or URL with the command's options (see `er server security-scan --help`).

## Reapply Firewall Policy

```bash
er server reapply-firewall my-server
```

Re-applies EasyRunner's canonical host firewall policy on an existing server. It is idempotent — only missing rules are added and stale ones removed — and is the way to backfill new firewall rules (for example mesh-related rules) onto servers initialized by an older CLI version.

## SSH Troubleshooting

```bash
er server ssh-connect-test my-server --username root
```

Use this when `er server init`, `er app deploy`, or logs commands cannot connect.

## Reverse Proxy Logs

```bash
er server logs my-server --lines 100
er server logs my-server --since "1 hour ago"
```

These logs come from the Caddy reverse proxy service on the web host.

## Intrusion Prevention

```bash
er server fail2ban-status my-server
```

Use this to inspect Fail2Ban jail status, policies, and banned IPs.

## EasyRunner Stack Lifecycle

```bash
er server easyrunner-stop my-server
er server easyrunner-start my-server
```

Use these carefully. Stopping the EasyRunner stack can interrupt app routing.
