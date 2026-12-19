# remoterm

Persistent multi-session remote terminal server in Rust.
Named sessions survive client disconnects and server restarts.
Web UI and SQLite state sit in one binary.

## Build

Target: Rust 1.100.1 stable, edition 2024.

```bash
cargo build --release -p remoterm-server
```

## Run

```bash
./target/release/remoterm-server --listen 127.0.0.1:8787
```

Open `http://127.0.0.1:8787/`.
Docker path: `docker compose up -d`.

## API

| Method | Endpoint | Use |
|---|---|---|
| GET | `/healthz` | Health check |
| GET | `/api/sessions` | List sessions |
| POST | `/api/sessions` | Create session |
| GET | `/api/sessions/:id` | Get session |
| PATCH | `/api/sessions/:id` | Rename session |
| DELETE | `/api/sessions/:id` | Delete session |
| POST | `/api/sessions/:id/restart` | Restart session |
| POST | `/api/sessions/:id/stop` | Stop session |
| POST | `/api/sessions/:id/archive` | Archive session |
| POST | `/api/sessions/:id/restore` | Restore session |
| GET | `/ws/:id` | WebSocket attach |

## Test

```bash
cargo test --workspace
cargo clippy --workspace -- -D warnings
```

## Origin

Fork of remoterm by Karan Sharma.
License: MIT. See `LICENSE`.
CoffeeInit changes sit in `NOTICE.md`.
