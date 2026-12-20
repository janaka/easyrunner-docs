# App Secrets

App secrets are per-app values stored in EasyRunner's encrypted secrets vault. At deploy time each secret is handed to the services that [declare it](#declare-secrets-per-service) in the Compose-format file.

!!! warning "A secret must be declared to reach a container"
    Storing a secret is not enough on its own. A service only receives a secret if its `environment:` block names it. See [Declare Secrets per Service](#declare-secrets-per-service).

The vault is designed to keep the same security posture while avoiding prompt fatigue. On macOS, commands that need several secrets use one master-key access path instead of triggering an approval prompt for every individual key. Operations that reveal or export sensitive material still require user presence when the configured unlock window has expired.

## Set a Secret

```bash
er app secret set my-app DATABASE_URL
```

With no value flag, the CLI prompts for the value with hidden input so it does not appear in shell history. You can also supply the value non-interactively:

=== "Hidden prompt (default)"

    ```bash
    er app secret set my-app DATABASE_URL
    ```

    Best for typing a value by hand — it never reaches your shell history.

=== "From a file"

    ```bash
    er app secret set my-app SERVICE_ACCOUNT_JSON --value-file ./service-account.json
    ```

    Reads the value from a file. Use this for **large or multi-line secrets**
    (e.g. JSON keys) that exceed the hidden prompt's ~1024-byte single-line
    limit. A single trailing newline is stripped.

=== "From stdin"

    ```bash
    jq -c . service-account.json | er app secret set my-app SERVICE_ACCOUNT_JSON --value-file -
    ```

    `--value-file -` reads from stdin, so you can pipe a value in from another
    command without it touching disk.

=== "Inline (discouraged)"

    ```bash
    er app secret set my-app DATABASE_URL --value "postgres://..."
    ```

    `--value`/`-v` is convenient in scripts but the value is visible in shell
    history and process listings — prefer `--value-file` for anything sensitive.

## Generate a Secret

```bash
er app secret generate my-app SESSION_SECRET --length 48
```

Use generated secrets for tokens, session keys, and app-specific random values.

## Read, List, Delete

```bash
er app secret get my-app DATABASE_URL
er app secret list my-app
er app secret delete my-app DATABASE_URL
```

`list` shows each secret name alongside a **masked preview** of its value — the last 4 characters, with short values fully masked — so you can tell two secrets apart or confirm a rotation without revealing the full value:

```text
DATABASE_URL       ••••••6f3a
SESSION_SECRET     ••••••••
```

!!! note "Secret values stay hidden"
    The `list` preview never shows the full value. Use `get` only when you
    intentionally need to reveal one. Listing previews are supported on macOS;
    on other platforms `list` returns an empty result.

## Push Secrets to Their Destinations

Use `push` when you want EasyRunner to sync all secrets for an app to the places that need them:

```bash
er app secret push my-app my-server
```

`push` updates the stored values; it does not restart anything. Running containers pick up a new value the next time they are restarted by a deploy.

The push command routes secrets by name:

| Secret name | Destination |
| --- | --- |
| `DATABASE_URL`, `SESSION_SECRET`, etc. | The web host, as Podman secrets for the app. |
| `GH_SECRET_<NAME>` | GitHub Actions repository secret named `<NAME>`. |
| `EASYRUNNER_*` | Skipped. These are reserved for EasyRunner itself. |

For GitHub Actions sync, the app must have a repository URL and GitHub must be linked:

```bash
er link github
er app secret set my-app GH_SECRET_DEPLOY_TOKEN
er app secret push my-app my-server
```

This keeps CI/build-time secrets and runtime secrets out of source control without copying values through the browser.

## Reserved EasyRunner Secrets

Secrets beginning with `EASYRUNNER_` are reserved for EasyRunner itself. They are stored like other app secrets but are not exposed to the running container.

Current reserved examples for GHCR Flow B pulls:

```bash
er app secret set my-app EASYRUNNER_GHCR_USERNAME
er app secret set my-app EASYRUNNER_GHCR_PAT
```

!!! note "Reserved secrets vs. injected metadata"
    This reserved rule is about secrets *you set*. Separately, EasyRunner *injects* its own read-only `EASYRUNNER_*` metadata variables (such as `EASYRUNNER_APP_URL`) into your container at deploy time. Those are provided by EasyRunner, not secrets you manage. See [Auto-Injected Environment Variables](../reference/compose-labels.md#auto-injected-environment-variables).

## Declare Secrets per Service

A secret reaches a container only if that service **declares** it. Declaring means adding the variable name to the service's `environment:` block with **no value**. This is the standard Compose way of saying "this value is supplied from outside".

=== "Map form"

    ```yaml
    services:
      web:
        environment:
          NODE_ENV: production   # (1)!
          DATABASE_URL:          # (2)!
          STRIPE_KEY:
      db:
        environment:
          POSTGRES_PASSWORD:     # (3)!
    ```

    1. A plain value, written in the file. Not a secret.
    2. No value: filled from the app secret named `DATABASE_URL`.
    3. Only the `db` service gets this one. `web` never sees it.

=== "List form"

    ```yaml
    services:
      web:
        environment:
          - NODE_ENV=production
          - DATABASE_URL   # (1)!
          - STRIPE_KEY
    ```

    1. A name with no `=` is a declared secret.

The value itself never goes in the file. EasyRunner hands each declared secret to the container as a Podman secret, not as a plain environment line in the generated service config.

Rules worth knowing:

- **A secret no service declares is not injected anywhere.** The deploy prints a warning naming it, which also catches typos.
- **A declared name with no matching app secret** prints a warning, and that container starts without the variable.
- **The secret must be the whole variable.** Placing a secret inside a longer value, such as `postgres://user:${DB_PASSWORD}@db/app`, is not supported. Store the full connection string as one secret instead.
- **`EASYRUNNER_*` secrets are never injected**, even if declared. They are [reserved](#reserved-easyrunner-secrets).

!!! danger "Breaking change in v0.75: undeclared secrets are no longer injected"
    Before v0.75, every app secret was injected into every container automatically. Now each service only gets the secrets it declares, so a database password is no longer visible to your web container unless it asks for it.

    An app whose Compose-format file does not declare its secrets **loses them on its next deploy** and will likely fail to start.

    **To migrate:** for each secret, add a value-less `environment:` entry under every service that needs it, then redeploy. For Flow B, re-run `er app update-details --compose-file ...` first so the stored copy is updated. Watch the deploy output for "no service declares it" warnings.

Keep sensitive values out of Compose-format files and source control; store them as app secrets instead.

Sensitive reads are gated. Commands such as `er app secret get`, `er app secret generate`, `er backup init`, `er backup run`, and `er server run-sudo` may ask for Touch ID or your device password on macOS when the unlock window has expired. The default unlock window is **60 minutes** — a successful presence check keeps subsequent sensitive commands uninterrupted for that period.

## Rotation

To rotate a secret, set it again and redeploy:

```bash
er app secret set my-app SESSION_SECRET
er app deploy my-app my-server
```

The redeploy only restarts the services that declare the changed secret (plus any service that depends on them). Everything else keeps running. See [What Restarts on Redeploy](operations.md#what-restarts-on-redeploy).

If the app is already deployed and you only need to refresh stored secrets on the host or in GitHub Actions, use:

```bash
er app secret push my-app my-server
```
