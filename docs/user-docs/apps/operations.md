# App Operations

Use these commands after an app has been added and deployed.

## Inspect

```bash
er app list
er app show-details my-app my-server
er app status my-app my-server
```

`er app status` reports the app's runtime state on the server:

- **State** — running, not running, or not deployed.
- **Readiness** — whether the web service is listening on its `service.port` (`listening`, `not listening`, or `readiness unknown`). A `running` app can still be `not listening` if the process hasn't bound its port yet.
- **Containers** — each container with its live **CPU %** and **memory** use.

Add `--json` for machine-readable output to script against or pipe into `jq`:

```bash
er app status my-app my-server --json
```

!!! tip "Server-wide view"
    `er server status <server>` shows the same readiness and resource figures for
    every app on a host at once. See [Server Operations](../servers/operations.md#health-and-status).

## Logs

```bash
er app logs my-app my-server --lines 100
er app logs my-app my-server --since "1 hour ago"
```

Logs come from the systemd user journal for the containers generated from your service entries.

## Lifecycle

```bash
er app stop my-app my-server
er app start my-app my-server
er app restart my-app my-server
```

| Command | What it does |
| --- | --- |
| `er app start` | Starts services that are stopped. It never restarts a service that is already running, and reports what it did per service. |
| `er app stop` | Stops every service in the app. |
| `er app restart` | Stops then starts **every** service. Use this when you want to bounce the whole app. |

## Redeploy

```bash
er app deploy my-app my-server
er app deploy my-app my-server --branch main
```

Flow A can use `--branch`. Flow B deploys the stored image references and ignores branch selection.

If a deploy fails, `er app deploy` says so and exits with a non-zero status, so scripts and CI jobs can detect the failure.

### What Restarts on Redeploy

A redeploy only restarts a running service when something about it actually changed:

- its **image** changed (EasyRunner compares the real image contents, so a moving tag like `:latest` is handled), or
- its **configuration** changed (environment variables, volumes, ports, labels, domains, and so on), or
- a **secret it declares** was added, removed, or given a new value.

Everything else keeps running. Shipping a new version of your web service no longer restarts its database or cache.

The deploy output tells you what happened to each service:

```text
   ⏸  db: unchanged, left running
   🔄 web: image changed, restarted
   🔄 worker: restarted because web restarted
```

A few details:

- **Dependents restart too.** If service B lists service A under `depends_on`, restarting A also restarts B. Restarting the app never touches the database, but restarting the database restarts the app that depends on it.
- **Stopped services are started.**
- **There is no force-restart flag on deploy.** To restart everything, use `er app restart`.

!!! note "First deploy after upgrading to v0.75"
    The first deploy after you upgrade the CLI restarts every service once. After that, only changed services restart.

## Remove

```bash
er app remove my-app my-server
```

!!! warning "Data and volumes"
    Understand where your app stores data before removing or redeploying stateful services. For production databases, prefer managed database providers unless you have a backup and restore plan.
