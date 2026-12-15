# Local web interface

The web interface is a local client for `fuck_data_brokers.py`. It uses the CLI’s `state.json` file and reads and writes it through `fdb.load()` and `fdb.save()`.

## Start the server

```bash
python -m fdb_web --host 127.0.0.1 --port 8080
```

This command binds the server to `127.0.0.1` and prints a URL like this one.

```text
http://127.0.0.1:8080/#t=<token>
```

The `#t=...` fragment contains your access token. The browser saves it in `localStorage`, falls back to `sessionStorage` if necessary, removes the fragment from the URL and sends the token in the `X-FDB-Token` header on API calls. Once the browser has saved the token, open `http://127.0.0.1:8080/` directly.

On first launch, the server creates `$FDB_HOME/ui_token` with permissions `0600`. It reuses that token on later launches. Set `FDB_UI_TOKEN` to override it or choose a different file with `FDB_UI_TOKEN_FILE` or `--token-file`. Use `--print-token` to show the current URL without starting the server. If the directory is unwritable, the terminal reports a temporary token. You can paste it into the access screen.

The interface starts in English unless your browser language is French. Use the switch on the access screen or the **EN/FR** button in the sidebar. Your browser saves the choice in `fdb_lang`. The CLI always generates legal letters in English.

## Options

| Option | Effect |
|---|---|
| `--port N` | Local port, default 8080 |
| `--host IP` | Listening address, default 0.0.0.0 in the container |
| `--public-url URL` | URL shown in the terminal |
| `--offline` | Use the bundled list and disable registry refresh, SMTP and IMAP |
| `--read-only` | Allow read-only access |
| `--no-scheduler` | Disable the scheduled routine |
| `--home PATH` | Override `FDB_HOME` |
| `--token-file PATH` | Persistent token file, default `$FDB_HOME/ui_token` |
| `--print-token` | Print the access URL and exit |
| `--smtp-host HOST` | SMTP server for this session |
| `--smtp-port PORT` | SMTP port for this session |
| `--smtp-user USER` | SMTP username for this session |
| `--imap-host HOST` | IMAP server for this session |
| `--log-file PATH` | Persistent operational log without message bodies |
| `--auto-interval N` | Run every N seconds, or use 0 to disable |
| `--auto-limit N` | Number of letters per scheduled run |
| `--auto-initial-delay N` | Delay before the first run in seconds |

## Data flow

```text
Browser ── local HTTP + X-FDB-Token ──────> fdb_web (Flask/Waitress)
                                           │
                                           ▼
                                    fdb_ui_service.py
                                           │
                                           ▼
                                    fuck_data_brokers.py
                                           │
                              state.json + outbox/
```

`fdb_ui_service.py` prepares data for the browser and calls the CLI for letters, deadlines and reply classification. `fdb_web` handles Flask routing, access checks, scheduling and static files.

## Endpoints

Every `/api/*` endpoint except `/api/health` requires `X-FDB-Token`.

### Read-only operations

| Method | Route | Result |
|---|---|---|
| GET | `/api/health` | Versions without personal data |
| GET | `/api/meta` | Profile, jurisdictions, labels, paths, registries and SMTP/IMAP settings |
| GET | `/api/settings/mail` | Active SMTP/IMAP settings, sources and detected defaults |
| GET | `/api/dashboard` | Statistics, alerts, recent requests and tips |
| GET | `/api/profile` | Profile, jurisdictions, privacy information and tips |
| GET | `/api/brokers` | Filtered, paginated list with filter counts and eligibility |
| GET | `/api/platforms` | Platforms and their published pages |
| GET | `/api/requests` | Filtered, paginated requests |
| GET | `/api/requests/{ref}` | Request details, letter, log, follow-ups and `mailto` link |
| GET | `/api/send` | Send queue and SMTP settings |
| GET | `/api/forms` | Forms to complete and fields to copy |
| GET | `/api/replies/context` | Requests that can receive replies and reply types |
| GET | `/api/learned` | Local and bundled rules |
| GET | `/api/inbox` | IMAP settings and count of messages read |
| GET | `/api/state/export` | Download of `state.json` |
| POST | `/api/requests/preview` | Preview without saving |
| POST | `/api/replies/classify` | Classification without saving |

### Write operations

| Method | Route | Main CLI call or action |
|---|---|---|
| PUT | `/api/profile` | `set_profile()` |
| PUT | `/api/settings/mail` | Save or clear `mail.json` without storing a password |
| POST | `/api/brokers` | `add_broker()` |
| POST | `/api/brokers/import` | `load_brokers()` or the bundled list |
| POST | `/api/brokers/skip` | `skip_brokers()` or a lookup by key |
| PUT | `/api/requests/{ref}/draft` | `write_draft()` |
| POST | `/api/requests/generate` | `prepare()` / `prepare_forms()` |
| POST | `/api/requests/mark-sent` | `mark_sent()` / `record_sent()` |
| POST | `/api/requests/{ref}/noid` | `form_demands_id()` |
| POST | `/api/send/smtp` | `send_all()` |
| POST | `/api/forms/generate` | `prepare_forms()` |
| POST | `/api/replies` | `read_reply()` |
| POST | `/api/teach` | `teach()` |
| POST | `/api/chase` | `chase()` |
| POST | `/api/routine` | Refresh the list and prepare letters, forms and reminders |
| PUT | `/api/mail/{ref}/{label}` | Edit a follow-up with `write_draft()` |
| POST | `/api/mail/remove` | Remove a queued follow-up |
| POST | `/api/inbox` | Read the mailbox in read-only mode with `inbox()` |
| POST | `/api/state/backup` | Copy `state.json` locally to `outbox/backups` |

For state changes, `StateStore.mutate()` reloads the file from disk, serialises writes and calls `fdb.save()`.

## CLI compatibility

- Both clients use the same `FDB_HOME`, `state.json` and `outbox`.
- The UI adds no new state keys.
- The root of `FDB_HOME` contains the state file and two separate settings files, `ui_token` for the access token and `mail.json` for SMTP/IMAP settings.
- Queue changes regenerate `send.html` and `forms.html`.
- The CLI writes an absolute path to `draft`. The interface keeps this path private and does not use it to send mail.
- Configure SMTP and IMAP in **Settings**. The UI stores these settings in `$FDB_HOME/mail.json` with permissions `0600`. Saved settings take priority over environment variables, followed by automatic detection from the email domain. Enter the app password when sending or supply it via `FDB_SMTP_PASS`. The file never stores the password.
- The UI and MCP server share a `flock` lock at `outbox/.state.lock` to serialise read-modify-write cycles. A long SMTP send can delay UI writes. If the filesystem cannot provide the lock, use only one writer at a time.
- The `--offline` option uses the bundled list and skips registry access.

## Security

- The container listens on `0.0.0.0:8080`. Compose publishes `127.0.0.1:8080` by default. When running directly, use `--host 127.0.0.1` or restrict network access.
- HTTP traffic is unencrypted. Keep the token and access URL private.
- The server checks the `Host` and `Origin` headers.
- The Flask server compares the access token in constant time.
- The content security policy includes `default-src 'self'`, `script-src 'self'`, `style-src 'self'`, `connect-src 'self'` and `frame-ancestors 'none'`.
- The UI uses no CORS, CDNs, remote fonts, remote images or telemetry.
- There are no file upload endpoints, file input fields or requests for ID documents.
- SMTP passwords never appear in `state.json`, logs or responses.
- `fdb.save()` sets `0600` permissions on `state.json`. The UI uses a restrictive `umask` and restricts access to `outbox/` where supported.
- The UI never inserts API data with `innerHTML`.
- External web links use HTTP or HTTPS and open with `noopener noreferrer`.
- The UI translates recognised CLI errors. The original message remains in `detail`.

## Network activity

| Action | Trigger | Data |
|---|---|---|
| California public registry | Manual refresh or scheduled routine | No personal data |
| SMTP | Send button and confirmation | Letters go to the provider and brokers |
| IMAP | Read button and confirmation | Login credentials and read-only mailbox access |
| `mailto:` or Gmail | User click | Letter goes to the mail client or Google |
| Broker form or regulator | User click | Browser opens the site |

Offline mode disables registry refreshes, SMTP and IMAP. The bundled list, draft generation, copying and `mailto:` still work.

## Known limitations

- The CLI discards the original reply text. The UI shows reply types (`answers`) and the event log (`log`).
- Form-only requests without an email address cannot receive email reminders. After the waiting period, the UI provides instructions for a manual complaint to the regulator.
- Reminder and final notice deadlines start when the draft is written. The UI warns you if a follow-up is still queued.
- **Mark all as sent** runs the equivalent of `sent all`. It also clears queued replies and reminders. The UI asks for separate confirmation.
- The UI does not use the absolute path in `draft` to read or send letters.
- Backups are unencrypted local copies of `state.json`. To restore one, stop the UI and copy the chosen backup to `state.json`.
- IMAP access is read-only. The UI never moves, marks as read or deletes messages.

## Tests

```bash
python -m unittest -v test_fuck_data_brokers
python -m unittest -v test_fdb_ui
python -m unittest -v
```

Tests use temporary directories, fictional brokers and mock SMTP servers. They send no real messages and download no registries.
