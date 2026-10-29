## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Vibia/raw/main/docs/luna-ecosystem.svg)

Every Luna app is a Streamlit UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`: its data lives in Sentia's PostgreSQL, people sign in
through Sentia's `auth`, and model calls go to Sentia's Ollama. Orange lines are
Visia image URLs that other apps use: food images for Vita, room images for
Lumia, and cover art for Vibia. Grey dashed lines are planned: links into Fiora
(tax details from Lexia, transaction image and icon URLs from Visia). Luna Unia
is the one home for all of them, on port 42069: it checks which Luna stacks are
running and opens each one with the shared sign-in. The purple line is the mood and
beats of the track Vibia plays, which Lumia's lights follow.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI (`luna-vibia-ui`, `:18506`) | Streamlit | Gallery and list views, track dialog with player, 4.5:3 cover, and inline editing |
| MCP (`luna-vibia-mcp`, `:18005`) | FastMCP + REST, LangGraph | Upload, analysis, search, playlists, covers; the UI calls it with a bearer token |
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
to loop it.

## Cover art from Luna Visia

A track's cover is an image stored in Luna Visia. `set_track_cover` (or **Cover art**
in a track's dialog) accepts only Visia's immutable image-ID URLs
(`.../api/public/images/<image-id>`), checks that the image exists and is visible in
Visia, and stores Visia's canonical public URL. The model always searches Visia for an image that suits
the track before uploading and passes it to `upload_track` as `cover_url`; when none
fits, it omits the URL and the track gets the Luna Vibia audio placeholder, an image stored in Visia itself (set its image ID
with `LUNAVIBIA_PLACEHOLDER_COVER_ID`; while that is blank the cover stays empty). The UI
fetches covers from Visia over `luna_sentia_network`; tracks without one show a generated
placeholder. Visia must be running for covers to be set or shown.

## Data model

`track_metadata` holds one row per track: name, immutable `track_id`, size and SHA-256,
caption and tags, title, artist, generator notes, format, duration, sample rate,
channels, bitrate, tempo, key, energy, `cover_url`, the CLAP `embedding` (pgvector, HNSW
cosine index), a weighted full-text `search_vector`, and the hidden, favorite, and
public-URL fields. `vault_security` and `vault_config` are as in Luna Visia.
