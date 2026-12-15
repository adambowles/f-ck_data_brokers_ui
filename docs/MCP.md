# MCP

`fuck_data_brokers.py` also runs as a Model Context Protocol (MCP) server over standard input and output. A compatible assistant can manage the profile, broker list, letters, forms, replies and reminders.

The web interface and MCP server share `state.json`. In Docker, they use the same volume.

## Available tools

| Tool | Purpose |
|---|---|
| `fdb_status` | Show profile, broker count, requests and statuses |
| `fdb_setup` | Save the profile and jurisdiction |
| `fdb_import_brokers` | Download the public California registry |
| `fdb_add_broker` | Add a broker manually |
| `fdb_find_brokers` | Search the list |
| `fdb_skip_brokers` | Exclude brokers |
| `fdb_write_letters` | Draft deletion letters |
| `fdb_forms` | Prepare web forms |
| `fdb_form_demands_id` | Decline a request for ID |
| `fdb_send` | Send via SMTP using `FDB_SMTP_PASS` |
| `fdb_mark_sent` | Mark a request as sent manually |
| `fdb_read_reply` | Classify a reply and draft a follow-up |
| `fdb_routine` | Run the full routine without sending |
| `fdb_teach` | Learn a phrase from a reply |
| `fdb_more` | Show official options beyond brokers |
| `fdb_apps` | List platforms, shops and social networks |
| `fdb_chase` | Prepare reminders and identify regulators for complaints |

The server instructs assistants to ask for personal details, never invent them and request permission before sending. It also instructs them never to send ID documents or follow links in replies.

## Run on the host

```bash
python fuck_data_brokers.py mcp
```

For OpenCode V2, add the following configuration to `~/.config/opencode/opencode.json`.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "fdb": {
        "type": "local",
        "command": ["python3", "/path/to/fuck_data_brokers.py", "mcp"],
        "cwd": "/path/to",
        "environment": { "FDB_HOME": "/path/to/.fuck_data_brokers" }
      }
    }
  }
}
```

Run `opencode mcp list`, then `/mcps` to check the connection.

## Run in Docker (recommended)

The `fdb-mcp` service shares the UI’s `fdb-data` volume and `FDB_HOME=/app/data`.

```bash
docker compose run --rm -T fdb-mcp
```

- `--rm` removes the container when the MCP session ends.
- `-T` disables TTY allocation to keep standard output clean for JSON-RPC.
- The `mcp` profile keeps this service out of a normal `docker compose up -d`.
- The Compose build override applies to `fdb-ui`. Check the `fdb-mcp` image separately if you need both services to use a local build.

To run with the build override included, use both Compose files.

```bash
docker compose \
  -f docker-compose.yml -f docker-compose.build.yml \
  -p fdb-ui run --rm -T fdb-mcp
```

The following example configures OpenCode V2.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "fdb": {
        "type": "local",
        "command": ["docker", "compose",
                    "--project-directory", "/path/to/f-ck_data_brokers_ui",
                    "-f", "/path/to/f-ck_data_brokers_ui/docker-compose.yml",
                    "-f", "/path/to/f-ck_data_brokers_ui/docker-compose.build.yml",
                    "-p", "fdb-ui", "run", "--rm", "-T", "fdb-mcp"]
      }
    }
  }
}
```

To use the published configuration alone, remove the second `-f` and its filename.

## Manual test

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | docker compose run --rm -T fdb-mcp
```

Standard output should contain only JSON-RPC objects. Compose writes its own messages to standard error.

## Mail settings

The UI, MCP server and CLI all read SMTP and IMAP settings from `mail.json`. Settings saved in the UI take priority over `FDB_SMTP_HOST`, `FDB_SMTP_PORT`, `FDB_SMTP_USER` and `FDB_IMAP_HOST`. Automatic detection is the fallback. The password is never saved in `mail.json`. Set `FDB_SMTP_PASS` to use `fdb_send`.

## Shared state and locking

The UI and MCP server run in separate processes and both write to `state.json`.

- Each update acquires a shared `flock` lock on `outbox/.state.lock`.
- The UI also serialises its own writes with a local lock.
- SMTP sends hold the lock until they finish, so a long send can delay UI writes.
- On filesystems without locking support, the lock silently has no effect. Use only one writer at a time.

The lock is reentrant within the same thread, allowing nested calls.

## Security

- The MCP server opens no network ports.
- The MCP container uses `read_only`, `cap_drop: ALL` and `no-new-privileges`.
- You can supply `FDB_SMTP_PASS` at runtime. It is never written to `state.json`.
- The MCP server never clicks links, sends ID documents or completes CAPTCHAs.
- An MCP client can read and change all saved state. Only connect it to an assistant you trust.
