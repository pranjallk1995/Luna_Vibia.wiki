## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Vibia/raw/main/docs/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Scientia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI (`luna-vibia-ui`, `:18504`) | React + TypeScript (Vite), served by a Starlette gateway | Gallery and list views, track dialog with player, 4.5:3 cover, and inline editing |
| MCP (`luna-vibia-mcp`, `:18004`) | FastMCP + REST, LangGraph | Upload, analysis, search, playlists, covers; the UI calls it with a bearer token |
| Listening | CLAP (GPU or CPU), librosa, ffprobe | Embedding, matched moods and instruments, tempo, key, energy |
| Captions | Sentia's Ollama (`CAPTION_MODEL`, text only) | Caption and tags from what CLAP heard and the measurements |
| Storage | Sentia's PostgreSQL (`lunavibia`, pgvector) and a track volume | Metadata, embeddings, full-text index; the audio files |
| Covers | Luna Visia | Images by immutable ID URL, fetched over `luna_sentia_network` |

## How a track is processed

```text
Upload (UI, MCP tool, upload link, or HTTP API)
  -> measure    ffprobe: format, duration, embedded tags; librosa: tempo, key, energy
  -> listen     CLAP (laion/clap-htsat-unfused, GPU or CPU): one embedding for the sound, plus
                the moods, genres, instruments, and settings it matches
  -> provenance tags naming an AI generator (Suno, Udio, Lyria, MusicGen, ...) -> "ai info"
  -> describe   Luna Sentia's model (Qwen3-VL, text only) writes a caption and tags from
                what CLAP heard, the measurements, and any title, artist, or generator notes
  -> store      the file in the track volume; metadata and the embedding in PostgreSQL
```

The steps run as a LangGraph graph (`mcp/app/services/analysis_graph.py`): listen and
the provenance check run in parallel after measuring. The caption model never hears
the audio; it turns the evidence into words, and is told to keep only matches that
agree with each other and the measurements.

- **CLAP** maps music and text into one 512-dimensional space. A track is heard as up
  to six 10-second clips spread over its length, whose embeddings are averaged. It
  runs on the GPU when there is one and on the CPU otherwise (see
  [GPU listening](https://github.com/pranjallk1995/Luna_Vibia/wiki/Getting-Started#gpu-listening-optional)); the weights are baked into the image.
- **Generator notes** are the strongest signal: when an assistant generated the music,
  it should pass the prompt or style it used as `notes` with the upload. They are stored
  and used for the caption.

## Search and playlists

Search embeds the request with CLAP's text side and ranks every visible track by its
cosine similarity to the sound, blended with the full-text rank of its name, caption,
title, artist, and tags (75% meaning, 25% words; `SEMANTIC_WEIGHT` in
`mcp/app/core/config.py`). Tags and minimum or maximum length narrow the results.

`suggest_playlist` turns a mood into a looping playlist: it takes the 60 best matches,
drops those well below the best one, then picks tracks one at a time by how well they
fit minus how much they sound like the tracks already picked, until the requested
length is filled. With too little fitting music it returns a shorter playlist and says
to loop it. Nothing is saved until it is passed to `create_playlist`.

## Selecting many tracks

**Select** in the web UI picks many tracks across pages and searches: click, shift-click
a range, or **Select all**. A bar then favorites, unfavorites, hides, restores, or deletes
them together, or edits them together: add and remove tags, find and replace text in
descriptions, or give them all one description. Tracks that could not be changed are
reported and stay selected. These requests send at most 100 tracks each to
`POST /api/tracks/delete`, `/api/tracks/metadata`, `/api/hidden/delete`, and
`/api/hidden/tracks/metadata`, each track applied on its own, with per-track errors under
`failed`.

## Playlists

Playlists are saved, named, ordered lists of tracks, in the **Playlists** tab and through
the playlist tools below. They hold tracks by `track_id`, so renaming a track keeps it in
place and deleting one takes it out. A hidden track drops out of every playlist while
hidden and comes back at the end when it is shown again. Names are unique whatever their
case.

The tab plays a playlist in the browser. **Shuffle** plays it in a random order without
changing the saved order, and **Repeat** cycles off, all (start again after the last
track), and one (play the current track again). The track view has the same Repeat:
all carries on to the next track and round to the first. Rows move up and down, come
out, or play from that track, and **Add tracks** picks from the library by name or tag.
On the host's speakers, `play_playlist` takes `shuffle` and `loop`.

The player belongs to the page, not the tab: it sits above every tab, stuck to the top,
and keeps playing while you browse. Closing a track view while its song plays hands the
song to the same player, which carries on from that second with the tracks after it.
Hidden tracks stop instead. Starting a song in a track view stops the page's player, so
two never play at once. One **volume** slider, remembered between visits, sets both the
page's player and the track view. The owner also gets a slider and mute button for the
host speakers, beside the line that says what is playing on them; it changes that
speaker's own volume, as `set_volume` does, and nobody else can use it.

## Hidden tracks

Hidden tracks are never reachable through MCP tools or playlists. In the web UI they
wait for your [hidden-items PIN](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#hidden-items-pin):
it unlocks them until you leave the tab or stay idle for 10 minutes, and while they are
locked their files and covers are refused too.

## Cover art from Luna Visia

On the page, a track that still shows the placeholder has an **Add cover** button on its art, and every track's dialog has **Upload cover**. Choose a picture and Vibia fits it to 3:2, stores it in Luna Visia (tagged `cover art`, `luna vibia`, and the track's name), and sets it as the cover. Storing waits while Visia captions it.

When a model generates a song for Vibia, it uploads the song first and generates cover art afterwards: it calls `upload_track` as soon as the music exists, then passes the art to `update_track_cover`. The server's MCP instructions, the tool's description, and the upload's `cover_hint` all ask for this order, because generating an image can end the model's turn. If that happens, the song is already saved with the placeholder, and asking the model to continue sets the cover. An upload retried as a duplicate that still has the placeholder asks for the art again.

Art the model already has can go in the upload itself, as `cover_file`, `cover_url`, or `cover_content_base64`. If it cannot be stored, the track stays saved with the placeholder and the result's `cover_error` says to retry with `update_track_cover`. Uploads through `create_upload_link` also return a `cover_hint`.

Models copy a music link by retyping it, which can garble a long signed link. Vibia rejects a Google Storage link whose signature is malformed before downloading it, and when a host refuses a link, the error tells the model to copy it again rather than generate the music again. Signed links are left out of errors and logs, which name each tool called and any failed upload.

To generate cover art, ask in chat (for example "make a cover for Midnight_Cafe"). A model that can generate images creates one, with the song's title written clearly on it, and passes it to `update_track_cover`. Every cover shows its song's title: the server's instructions, the tool descriptions, and the `cover_hint` (which names the title) all ask for it. Luna Vibia sends it to Luna Visia, which stores, captions, and tags it (`cover art`, `luna vibia`, the track's name), then sets Visia's stable public URL as the cover. If Visia cannot store the image, the cover stays as it was. A retried call with the same image returns the stored copy instead of a duplicate. Uploads without a cover get a `cover_hint` that asks for generated art. Storing covers needs `LUNAVISIA_COMPANION_TOKEN`, set to the same value here and in Luna Visia.

A track's cover is an image stored in Luna Visia. `set_track_cover` (or **Cover art**
in a track's dialog) accepts only Visia's immutable image-ID URLs
(`.../api/public/images/<image-id>`), checks that the image exists and is visible in
Visia, tags it `luna vibia` and `cover art` there, and stores Visia's canonical public URL.
Every Visia image Vibia uses, the placeholder included, carries those tags, so
`search_images(tags=["luna vibia"])` in Visia lists every cover. An image Luna Vita uses
(tagged `luna vita`) is refused, since food photos never show a track's title. A linked
image must already show the track's title; when there is none, it omits the URL and the track gets the Luna Vibia audio placeholder, an image stored in Visia itself (set its image ID
with `LUNAVIBIA_PLACEHOLDER_COVER_ID`; while that is blank the cover stays empty). The UI
fetches covers from Visia over `luna_sentia_network`; tracks without one show a generated
placeholder. Visia must be running for covers to be set or shown.

## Data model

### Database diagram

Each person's schema (`u_<id>` in the `lunavibia` database) holds these tables, drawn from the live database. Lines are foreign keys; a table without one is joined by value (a name, a date, an ID kept as text). `PK` marks primary keys, `FK` foreign keys, `UK` unique columns.

```mermaid
erDiagram
    playlist_tracks {
        uuid playlist_id PK, FK
        uuid track_id PK, FK
        int4 position
        timestamptz added_at
    }
    playlists {
        uuid playlist_id PK
        text name
        text description
        timestamptz created_at
        timestamptz updated_at
    }
    starter_pack {
        bool singleton PK
        text state
        text source
        timestamptz decided_at
        timestamptz loaded_at
    }
    starter_received {
        uuid source_track_id PK
        timestamptz received_at
    }
    track_beats {
        bpchar content_sha256 PK
        float4 tempo_bpm
        float4_array beats
        float4_array strengths
        timestamptz created_at
    }
    track_metadata {
        text name PK
        uuid track_id
        int8 size_bytes
        bpchar content_sha256
        text caption
        text_array tags
        text analysis_model
        text audio_format
        float4 duration_seconds
        int4 sample_rate
        int4 channels
        int4 bitrate
        text title
        text artist
        text notes
        float4 tempo_bpm
        text musical_key
        float4 energy
        text cover_url
        vector embedding
        timestamptz created_at
        timestamptz updated_at
        tsvector search_vector
        bool hidden
        bool favorite
        text public_url
        int4 showcase_rank
        bool starter
    }
    vault_config {
        bool singleton PK
        text public_base_url
        timestamptz updated_at
    }
    vault_security {
        bool singleton PK
        bytea password_salt
        bytea password_hash
        bytea reset_pin_salt
        bytea reset_pin_hash
        int4 iterations
        timestamptz updated_at
    }
    playlists ||--o{ playlist_tracks : "playlist_id"
    track_metadata ||--o{ playlist_tracks : "track_id"
```

`track_metadata` holds one row per track: name, immutable `track_id`, size and SHA-256,
caption and tags, title, artist, generator notes, format, duration, sample rate,
channels, bitrate, tempo, key, energy, `cover_url`, the CLAP `embedding` (pgvector, HNSW
cosine index), an optional similarity `showcase_rank`, a weighted full-text `search_vector`, and the hidden, favorite,
starter, and public-URL fields. `starter_received` records which of the owner's starter tracks a person has been given. `playlists` holds each playlist's name and description, and
`playlist_tracks` its tracks by `track_id` and position. `vault_security` and
`vault_config` are as in Luna Visia.

## Models

| Part | Model | Where it runs | Before changing it |
| --- | --- | --- | --- |
| Captions and tags | `CAPTION_MODEL` (default `huihui_ai/qwen3-vl-abliterated:8b-instruct`, text only), 16k context | Sentia's Ollama, on the GPU | Compare it on every stored track with [`model_evaluations/`](https://github.com/pranjallk1995/Luna_Vibia/blob/main/model_evaluations/README.md); afterwards `backfill_metadata` re-captions tracks made by another model |
| Listening and search | CLAP (`laion/clap-htsat-unfused`, `CLAP_MODEL` in `mcp/app/core/config.py`) | Here, on the GPU when there is one (`CLAP_DEVICE`), in its own process | Pinned in the image; a new CLAP needs every track heard again, and the caption evaluation scores with it, so compare captions before and after by hand |

`CAPTION_MODEL` must be in Sentia's `SENTIA_MODELS`; Sentia's
[Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model) lists every check to run first.

## The model outside Ollama

Besides the models it calls through Ollama, Luna Vibia runs one of its own, inside its
backend: CLAP (`laion/clap-htsat-unfused`), which hears each track and turns it, and every search, into an embedding, with mood hints for the caption model. It runs on the GPU when there is one, with a CPU copy as a last resort, in its own process, which exits after `GPU_MODEL_IDLE_SECONDS` (120) unused so the GPU is fully free again for Luna Sentia's resident chat model.

Its calls never pass through [Luna Sentia's model monitor](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#model-monitor), so the app counts them itself: whether the model is
loaded and on which device, its calls, failures, and busy time since the app started,
and the GPU memory this process holds (from torch, since WSL cannot split VRAM by
process). `GET /api/models` reports them, for the owner only, and the monitor's **Inside
the apps** card asks every ten seconds.

## Users and separate storage

Each person signs in with Google and has their own space in Luna Vibia: the schema `u_<id>` in the `lunavibia` database, and the folder `u_<id>` in the `luna_vibia_track_data` volume. It is created the first time they use the app. The owner adds, disables, and deletes people at Luna Sentia's `/admin`, and can hide this app from everyone else there; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#users-and-separate-storage).

### Connecting an MCP client

Add `https://<your vibia MCP host>/mcp` to your client, such as Claude or ChatGPT, as a custom connector using OAuth. The client signs you in with Google and shows an approval page; check the return address, then allow it. Its tools then act only on your data. A request without a valid token gets 401.

### The speakers belong to the owner

Only the owner can play on the host's speakers or change their volume, and nobody else can see what is playing. Everyone else has their own library, and their covers are stored in their own Luna Visia gallery. If the speakers are all you use it for, consider hiding Vibia from everyone else.

### Starter library

Everyone starts with the tracks the owner has chosen, as their own copy in their own library. They can rename or delete a copy without touching anyone else's. Copies take no extra disk space, because the files are hard links on one volume and every change to a stored track replaces its file rather than writing into it. Each copy has its own ID and public link, and keeps its caption, tags, cover, and listening embedding, so search and similarity order work straight away.

- Hidden tracks and favorites are never included.
- New uploads are not included unless the owner chooses them, so they stay private.
- Each track is given once: a copy someone deleted does not come back, and a name they already use keeps their own track.
- Later changes to the owner's original do not reach existing copies, and taking a track out of the library does not remove copies people already have.
- Playlists are not copied.

The owner chooses with the `set_starter_tracks` MCP tool. Everyone gets chosen tracks straight away, including people who joined earlier. Luna Visia's starter images work the same way.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

### Starter pack

A fresh install begins with 24 AI-generated instrumentals, from café jazz and lo-fi to ambient, horror and workout tracks, each with its cover art. On its first start, Vibia downloads them from this repository's [`starter-pack-v1` release](https://github.com/pranjallk1995/Luna_Vibia/releases/tag/starter-pack-v1) (about 120 MB) and adds them to the owner's library as starter tracks, so everyone who signs in gets them too. They arrive with their captions, tags, credits, tempo, key and CLAP embeddings, so search, similarity order and suggested playlists work at once, without listening to each one.

- Each cover is stored in this install's Luna Visia. Visia's own starter pack holds the same covers, and Visia answers identical bytes with the image it has, so none is stored twice. Storing covers needs `LUNAVISIA_COMPANION_TOKEN`, which has a localhost default; without it, the tracks load without covers.
- It loads once. An install that already had tracks when it first started with this version never loads it, and neither does one that has loaded it before, even after the tracks are deleted.
- A download that fails, or a Visia that cannot be reached yet, is tried again, up to ten times a minute apart, then on the next start.
- Set `LUNAVIBIA_STARTER_PACK_URL` blank in `.env` to start with an empty library, or point it at a pack of your own.

The pack holds the owner's starter tracks and their covers, and it is public, so choose only tracks you are happy for anyone to have. To make one from your own starter tracks:

```bash
docker compose exec mcp python -m app.services.starter_pack export /data/downloads/luna-vibia-starter-pack.zip
docker compose cp mcp:/data/downloads/luna-vibia-starter-pack.zip .
```

The code is in `mcp/app/services/starter_pack.py`.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

