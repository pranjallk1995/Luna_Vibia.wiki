## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until it
is healthy. Sentia's PostgreSQL holds Vibia's `lunavibia` database (with pgvector) and its
Ollama serves the caption model.

```sh
cd ../Luna_Sentia
docker compose up -d --wait postgres ollama adminer
docker compose run --rm postgres-init   # creates the lunavibia role and database
```

`LUNAVIBIA_DB_PASSWORD` in Sentia's `.env` must equal `POSTGRES_PASSWORD` in Vibia's.
To start Sentia and every Luna app together, use `../luna.sh start`; see the
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia#start-everything).

Create a private `.env` from `.env.example`:

```dotenv
POSTGRES_PASSWORD=replace-with-a-private-database-password
CAPTION_MODEL=qwen3-vl:8b-instruct
LUNAVISIA_API_URL=http://luna-visia-mcp:8000
LUNAVIBIA_PUBLIC_BASE_URL=https://vibia.example.com
LUNAVIBIA_API_TOKEN=replace-with-a-random-value-of-at-least-32-characters
LUNAVIBIA_ALLOWED_EMAILS=you@example.com
MCP_PUBLIC_URL=https://vibia-mcp.example.com
PULSE_SOCKET=/mnt/wslg/PulseServer
LUNAVIBIA_SPEAKER_HELPER_URL=http://host.docker.internal:18007
LUNAVIBIA_PLACEHOLDER_COVER_ID=
LUNA_SSO_URL=https://auth.example.com
LUNA_SSO_INTERNAL_URL=http://luna-sentia-auth:8000
```

- `LUNAVIBIA_API_TOKEN` is a shared secret between the UI and the MCP server; generate
  one with `openssl rand -hex 32`.
- `LUNAVIBIA_PUBLIC_BASE_URL` is the HTTPS origin of playable track URLs
  (`.../api/public/tracks/<track-id>`); route it to `127.0.0.1:18005`.
- Sign-in goes through Luna Sentia's single sign-on, as in every Luna app; see
  [Single sign-on](https://github.com/pranjallk1995/Luna_Sentia#single-sign-on).

```sh
docker compose up -d
```

- UI: <http://127.0.0.1:18506>
- Service health: <http://127.0.0.1:18005/health>
- MCP endpoint: <http://127.0.0.1:18005/mcp>
