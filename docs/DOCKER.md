# Docker

The image packages the Flask/Waitress interface and the CLI. It uses `python:3.12-slim` and installs Flask, Waitress and APScheduler at build time.

## Getting started

```bash
docker compose pull
docker compose up -d
docker compose logs -f fdb-ui
```

The logs show the local URL with its access token. Compose publishes the port on `127.0.0.1:8080` by default. To run the code in your checkout, follow the [local build instructions](CI.md#local-build).

Configure SMTP and IMAP under **Settings**. The UI and MCP server share `/app/data/mail.json`. This file never stores your app password. Enter it when sending or set `FDB_SMTP_PASS`.

The server writes the token to `/app/data/ui_token` with permissions `0600` and reuses it when you restart or recreate the container with the same volume. To retrieve the current URL without restarting, run the following command.

```bash
docker compose exec fdb-ui python -m fdb_web --print-token
```

The browser remembers the token in `localStorage`. Once you’ve opened the full URL with `#t=…`, you can use `http://127.0.0.1:8080/`. Set `FDB_UI_TOKEN=…` in the environment to override the saved token.

## Stop the services

```bash
docker compose down
```

This keeps the named volume `fdb-data`. **Running `docker compose down -v` also deletes the data.**

## Persistent data

The volume is mounted at `/app/data`.

```text
/app/data/
├── state.json          # profile, brokers, requests and learned rules
├── outbox/             # .eml drafts, send.html and forms.html
├── learned.json        # persistent copy of the bundled rules
├── ui_token            # persistent access token, permissions 0600
├── mail.json           # SMTP/IMAP settings from the UI, permissions 0600
└── logs/
    └── ui.log          # operational log without message bodies
```

`/app/learned.json` links to `/app/data/learned.json` so the CLI can use the same file. If it is missing from the volume, the entrypoint copies it from `/app/defaults/learned.json`.

To read the original `LICENSE` bundled in the image, run the following command.

```bash
docker run --rm --entrypoint cat fdb-ui:local /app/LICENSE
```

## Scheduled routine

The built-in scheduler runs the equivalent of `auto` without an external cron daemon. It refreshes the list, drafts letters, prepares forms and reminders and rebuilds the HTML pages. **It never sends email or reads your IMAP mailbox.**

Compose uses these defaults.

| Variable | Default | Purpose |
|---|---|---|
| `FDB_UI_AUTO_INTERVAL` | `604800` | Interval in seconds, or 0 to disable |
| `FDB_UI_AUTO_LIMIT` | `20` | New letters per run |
| `FDB_UI_AUTO_INITIAL_DELAY` | `60` | Delay before the first run in seconds |

To run daily, set the interval to 86,400 seconds.

```bash
FDB_UI_AUTO_INTERVAL=86400 docker compose up -d
```

Set up your profile before the first scheduled run. If a run fails, check the logs.

## Logs

The server rotates `/app/data/logs/ui.log` at 2 MB and keeps three archives. The log contains HTTP methods and paths, errors and routine summaries. It excludes letter bodies, passwords and query strings.

To follow the container logs, run the following command.

```bash
docker compose logs -f fdb-ui
```

## Run the CLI in a container

The entrypoint accepts Python commands.

```bash
docker compose run --rm fdb-ui python fuck_data_brokers.py status
docker compose run --rm fdb-ui python fuck_data_brokers.py find "people"
docker compose run --rm fdb-ui python -m unittest
```

These commands use the same `/app/data` volume. Avoid CLI writes while the UI is sending or editing a message.

## Backup and restore

Copy the state and learned rules to the host.

```bash
docker compose cp fdb-ui:/app/data/state.json ./state-backup.json
docker compose cp fdb-ui:/app/data/learned.json ./learned-backup.json
```

To restore the state file, stop the service before copying the backup.

```bash
docker compose stop
docker compose cp ./state-backup.json fdb-ui:/app/data/state.json
docker compose start
```

Restoration is manual. The UI never overwrites `state.json` with an imported file.

## Network access

By default, Compose publishes the port only on the host’s loopback interface.

```yaml
127.0.0.1:8080:8080
```

For LAN access, set the bind address, allowed hosts and public URL together.

```bash
FDB_UI_BIND_IP=203.0.113.10 \
FDB_UI_ALLOWED_HOSTS=203.0.113.10 \
FDB_UI_PUBLIC_URL=http://203.0.113.10:8080/ \
docker compose up -d
```

Replace the example address with your host’s IPv4 address. HTTP traffic is unencrypted. Anyone with the URL and token can read and change the data. Use a trusted network or an SSH tunnel. The container listens on `0.0.0.0` inside its isolated network. Compose exposes the published port to the host.

The startup output in `docker compose logs` includes the persistent token. Keep these logs private and exclude `ui_token` from shared backups. The token grants full access to the interface.

## Container security

- Runs as the non-root user `app`
- Uses a read-only root filesystem (`read_only: true`)
- Mounts `/tmp` as `tmpfs`
- Drops all capabilities with `cap_drop: ALL`
- Sets `no-new-privileges:true`
- Does not mount the Docker socket
- Accepts an app password in the UI without storing it in the Compose file
- Publishes the port on loopback by default
- Includes the original `LICENSE`
- Accepts `TZ` and `FDB_SMTP_PASS` as environment variables and never writes the password to `state.json`

## Run the MCP server in Docker

The interface and MCP server share the data volume. Start the MCP server on demand. It speaks JSON-RPC over standard input and output without opening a network port.

```bash
docker compose run --rm -T fdb-mcp
```

- The `fdb-mcp` service uses the `mcp` profile, so `docker compose up` skips it by default.
- Both services use the same volume and `FDB_HOME=/app/data`.
- `--rm` removes the container when the session ends.
- `-T` disables TTY allocation to keep standard output clean for JSON-RPC.

To check the published image, omit the build override and list the tools.

```bash
printf '%s\n' '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' \
  | docker compose run --rm -T fdb-mcp
```

The UI and MCP server use a shared `flock` lock at `outbox/.state.lock` to serialise read-modify-write cycles. A long SMTP send can delay a UI write until the send finishes.

The following example configures OpenCode V2 as an MCP client.

```jsonc
{
  "mcp": {
    "servers": {
      "fdb": {
        "type": "local",
        "command": ["docker", "compose",
                    "--project-directory", "/srv/fdb-ui",
                    "-f", "/srv/fdb-ui/docker-compose.yml",
                    "-f", "/srv/fdb-ui/docker-compose.build.yml",
                    "-p", "fdb-ui", "run", "--rm", "-T", "fdb-mcp"]
      }
    }
  }
}
```

See [MCP.md](MCP.md) for details of all 17 tools.

## Pin a version

`latest` follows the default branch. For a stable deployment, pin a release tag or an image digest.

```bash
FDB_UI_TAG=1.0.0 docker compose up -d
FDB_UI_IMAGE='ghcr.io/adambowles/f-ck_data_brokers_ui@sha256:<digest>' \
  docker compose up -d
```

Both Compose services use the same image. `FDB_UI_IMAGE` overrides the full reference, including the tag or digest. If unset, `FDB_UI_TAG` selects a tag and defaults to `latest`. To find the current digest, inspect the published image.

```bash
docker buildx imagetools inspect ghcr.io/adambowles/f-ck_data_brokers_ui:latest
```

A digest pins the architecture list and prevents automatic updates. Change it manually to upgrade. CI signs each published image using keyless signing. See [CI.md](CI.md) for verification commands.

## GHCR publishing and CI

The workflow in `.github/workflows/docker-publish.yml` tests pull requests, pushes to `main` and tags matching `v*`. On qualifying pushes and [manual runs on main](CI.md#triggers), it publishes to `ghcr.io/adambowles/f-ck_data_brokers_ui` with the following settings.

- `latest` on the default branch
- Semantic version tags such as `v1.2.3`
- Commit SHA tags
- `linux/amd64` and `linux/arm64` via QEMU and Buildx
- GitHub Actions caching with `type=gha`, provenance and an SBOM

If the GHCR package is private, run `docker login ghcr.io` first. CI uses no SMTP secrets.

## Test the image

```bash
docker build -t fdb-ui:test .
docker run --rm fdb-ui:test python -m unittest
```

Tests use temporary directories and mock servers. The optional JavaScript checks are skipped if the image lacks Node.js. The tests send no real messages and download no registries.
