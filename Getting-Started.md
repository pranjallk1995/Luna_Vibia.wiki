## Quickstart

On one machine you need no `.env`. Clone Vibia beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Vibia.git
./Luna_Sentia/luna.sh start vibia
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Vibia. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18504> and sign in as Sentia's owner with one click. Playing tracks on the host's speakers also needs the speaker helper; see [Start](https://github.com/pranjallk1995/Luna_Vibia/wiki/Getting-Started#start). To run your
local code instead, use `./Luna_Sentia/luna.sh start --build vibia`. Before giving Vibia a
public address, set your own secrets as described in [Start](https://github.com/pranjallk1995/Luna_Vibia/wiki/Getting-Started#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Vibia/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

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
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

A fresh clone needs no `.env`: `luna.sh start` runs Vibia with localhost defaults, where only Luna Sentia's owner may use it and the UI-to-backend token is `lunavibia-dev-token-for-localhost-only`. Set your own values before giving it a public (https) address; `luna.sh start` refuses a public app that still uses the default token.

To change them, create a private `.env` from `.env.example`:

```dotenv
POSTGRES_PASSWORD=replace-with-a-private-database-password
CAPTION_MODEL=huihui_ai/qwen3-vl-abliterated:8b-instruct
CLAP_DEVICE=auto
LUNAVISIA_API_URL=http://luna-visia-mcp:8000
LUNAVIBIA_PUBLIC_BASE_URL=
LUNAVIBIA_API_TOKEN=replace-with-a-random-value-of-at-least-32-characters
LUNAVIBIA_ALLOWED_EMAILS=*
MCP_PUBLIC_URL=http://localhost:18004
PULSE_SOCKET=/mnt/wslg/PulseServer
LUNAVIBIA_SPEAKER_HELPER_URL=http://host.docker.internal:18007
LUNAVIBIA_PLACEHOLDER_COVER_ID=
LUNA_SSO_URL=http://localhost:19001
LUNA_SSO_INTERNAL_URL=http://luna-sentia-auth:8000
```

- `LUNAVIBIA_API_TOKEN` is a shared secret between the UI and the MCP server; generate
  one with `openssl rand -hex 32`.
- `LUNAVIBIA_PUBLIC_BASE_URL` is the HTTPS origin of playable track URLs
  (`.../api/public/tracks/<track-id>`), such as `https://vibia.example.com` routed to
  `127.0.0.1:18004`; leave it blank without a tunnel. With a tunnel, `MCP_PUBLIC_URL` and
  `LUNA_SSO_URL` change to their public HTTPS addresses too.
- Sign-in goes through Luna Sentia's single sign-on, as in every Luna app; see
  [Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on).

```sh
docker compose up -d
```

- UI: <http://127.0.0.1:18504>
- Service health: <http://127.0.0.1:18004/health>
- MCP endpoint: <http://127.0.0.1:18004/mcp> (clients sign in; see Connecting an MCP client)

### Caption model

`CAPTION_MODEL` (`huihui_ai/qwen3-vl-abliterated:8b-instruct`, the model Visia, Lexia, Fiora and Luna Socia's photos use) must be listed
in Sentia's `SENTIA_MODELS`. It never hears the audio: it writes the caption and tags
from what CLAP heard and the measurements. Before changing it, compare the new model
with the current one on the whole library: [`model_evaluations/`](https://github.com/pranjallk1995/Luna_Vibia/blob/main/model_evaluations/README.md)
captions every stored track with both from the same evidence, without writing to the
database, and scores how well each caption matches the track's sound in CLAP's space,
how many tags the evidence supports, failures and time. The full list of checks is in
Sentia's [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

### GPU listening (optional)

A GPU is not required: without one, CLAP runs on the CPU, and a track takes about
0.6 s longer to hear. With an NVIDIA GPU, the `mcp` service is given it (`gpus: all` in
`docker-compose.yaml`) and CLAP runs there. On an RTX 5070, hearing a 45-second track
takes about 0.3 s instead of 0.9 s (preparing the clips stays on the CPU either way),
using about 0.85 GB of GPU memory beside Ollama's model. Search embeds only a short text, which is quick either way.

- **No NVIDIA GPU:** remove `gpus: all` from the `mcp` service, or Docker refuses to
  start it. Nothing else changes.
- **`CLAP_DEVICE`:** `auto` (the default) uses a CUDA GPU when one is visible and the
  CPU otherwise; `cuda` or `cpu` force one. `cpu` keeps CLAP off a GPU you want to
  leave to Ollama.
- **Moving between them** needs no re-analysis: CLAP runs in full precision on both, so
  embeddings made on the GPU match those made on the CPU.

CLAP keeps its place on the GPU. Luna Lexia's Docling reads a document on the CPU
whenever the GPU has less than 2 GB free, and releases its working memory after every
document. If a CLAP call still finds the GPU full, it tries twice more, 1 s and then 2 s
later, while Docling finishes its document, then runs that call on the CPU.

