## MCP tools

### Web UI

- `get_ui_link` - the link to open this app's web UI, to give the user; they sign in with their Luna account.
- **Web UI:** the **Sort** menu beside the search box orders the library by similarity (the default), newest or oldest, title, artist, length, tempo, or file size; the browser remembers the choice.

### Find and play

- `search_tracks` - rank tracks for a description ("upbeat electronic for a run"), with optional tags and length limits.
- `suggest_playlist` - a looping playlist for a mood or moment, about `minutes` long, without near-duplicates.
- **Web UI:** the **Sort** menu beside the search box orders the library by similarity (the default), newest or oldest, title, artist, length, tempo, or file size; the browser remembers the choice.
- `sort_tracks` - arrange the library: `order="similarity"` saves an order where neighbors sound alike, by the cosine similarity of their CLAP embeddings, and new tracks are slotted in beside their closest match; `order="newest"` clears it.
- `list_tracks` - visible tracks in the saved order or newest first, with captions, facts, `cover_url`, and playable `public_url`.
- `get_track_url` - the playable public URL of one track.

### Playlists

- `list_playlists` / `get_playlist` - the saved playlists, and one playlist's tracks in order.
- `create_playlist` - save a playlist, optionally with tracks (for example from `suggest_playlist`).
- `update_playlist` / `delete_playlist` - rename it or change its description, or delete it; its tracks stay in the library.
- `add_tracks_to_playlist` / `remove_tracks_from_playlist` - add tracks at a position or at the end, or take them out.
- `reorder_playlist` / `move_playlist_track` - put every track in a new order, or move one track to a position.
- `play_playlist` - play it on the host's speakers, in order or with `shuffle`, optionally looped; the saved order stays.

### Play on the host's speakers

- `play_tracks` - play tracks out loud, in order and optionally looped, on a speaker of the machine running Vibia. With several speakers connected and none named, nothing plays: it returns `choose_speaker` and the options so the LLM asks which one.
- `list_speakers` - the connected speakers (under WSL, Windows' Bluetooth speakers), with the current output marked.
- `switch_speaker` - move what is playing to another speaker; the current track resumes there at the second it had reached. `play_tracks` with the same queue does the same instead of restarting.
- `get_volume`, `change_volume`, `set_volume` - the volume (0-100) of the speaker the host plays on now: read it, turn it up or down (`by`, e.g. 10 or -10), or set it and mute or unmute it. Under WSL this is Windows' volume for that output, which a Bluetooth speaker follows, so everything playing on it changes.
- `repair_audio` / `get_audio_repair_status` - get playback working again when it fails with "Nothing was written into output file": the first starts `host/repair_audio.sh` on the host through the speaker helper, the second reports how it went. Owner only; needs the speaker helper.
- `get_playback_status` / `stop_playback` - what is playing (with `position_seconds` into the current track, and `track`: its caption, tags, tempo, and key), and stop it.

[Luna Lumia](https://github.com/pranjallk1995/Luna_Lumia) reads the same status from `GET /api/playback?output=0`
(`output=0` skips asking Windows for its current speaker) to light the room for each
track's mood, for example soft light blues with slow fades for a loop of sleep tracks.
For beat pulses it also reads `started_at`, the Unix time of the playing track's second 0,
and `GET /api/tracks/{name}/beats`: the beat times (seconds) and strengths (0-1) of the
whole track, which librosa works out the first time a track is asked for (about two
seconds) and the `track_beats` table keeps by file content.

The MCP container plays through the host's PulseAudio (or PipeWire) server, whose
socket `PULSE_SOCKET` mounts into it. On Linux, set it to `/run/user/1000/pulse/native`
(your user ID in place of 1000) and leave `LUNAVIBIA_SPEAKER_HELPER_URL` blank: every
speaker is listed.

Under WSL (the default, `/mnt/wslg/PulseServer`), WSLg exposes one output that plays on
Windows' default device, so a small helper on the WSL host picks the speaker:
`host/speaker_helper.py` lists Windows' connected Bluetooth speakers and, when the LLM
names one ("play something calm on the echo dot"), makes it Windows' default output
(through `host/windows_audio.ps1`); WSLg's audio follows. It uses only the Python
standard library and the shared `LUNAVIBIA_API_TOKEN`. Install it once as a user
service, from this directory:

```sh
mkdir -p ~/.config/systemd/user
sed "s#@VIBIA_DIR@#$PWD#g" host/luna-vibia-speakers.service > ~/.config/systemd/user/luna-vibia-speakers.service
systemctl --user daemon-reload && systemctl --user enable --now luna-vibia-speakers
```

The container reaches it at `LUNAVIBIA_SPEAKER_HELPER_URL`
(`http://host.docker.internal:18007`). Listing takes about 5 seconds, as PowerShell
reads Windows' devices. Restart Vibia after the host's sound server restarts (for
example after `wsl --shutdown`).

If Docker starts Vibia at boot before WSLg has made its socket, Docker creates a directory
at `/mnt/wslg/PulseServer`, and playback then fails with "Nothing was written into output
file". Ask the assistant to repair it (`repair_audio`), or run `host/repair_audio.sh` in WSL,
not PowerShell. It removes that directory if it is empty, restarts WSLg's sound server, and
recreates the MCP container, and it does nothing when audio already works. Add `--check` to
only report. After changing `host/`, run `systemctl --user restart luna-vibia-speakers`.

`luna.sh start` also starts `luna_vibia-speakers-1`, a container that only checks the helper's
`/health` every 30 seconds, so `docker ps` shows whether the helper is up (healthy) or not
(unhealthy). It is not waited for, so a stopped helper never holds Vibia up; with
`LUNAVIBIA_SPEAKER_HELPER_URL` blank it exits at once.

### Add and change

- `upload_track` - add MP3, WAV, FLAC, OGG/Opus, or M4A from a chat attachment (`file`), `track_url`, or `content_base64`, with optional `title`, `artist`, and generator `notes`, and cover art: a generated image as `cover_file`, `cover_url`, or `cover_content_base64` (stored in Luna Visia), or an existing Visia `cover_url`. Without one, the track gets the audio placeholder. Names are corrected and deduplicated like Visia's.
- `create_upload_link` - a single-use HTTPS link to POST a local file to (up to 200 MiB).
- `modify_track` - replace a track's audio; title, artist, notes, and cover are kept.
- `set_track_cover` - set the cover to a Luna Visia image, or to the audio placeholder when none fits.
- `update_track_cover` - store generated or attached cover art in Luna Visia and set it as the cover in one call.
- `draw_track_cover` - have Luna Sentia's image model draw a cover with the song's title on this machine, fitting its caption and tags, with optional `details`; it is stored and set like `update_track_cover`. `get_track_cover_drawing` says how it is going.
- `set_track_covers` - set up to 100 tracks' covers to Luna Visia images, or the placeholder, each entry reported under `updated` or `failed`.
- `search_track_covers` - find tracks by cover kind (`art`, `placeholder`, `none`), by the Visia image they use, or by words in the name, title, or artist, with each track's title and a count per kind.
- `update_track_metadata` / `update_tracks_metadata` - edit captions and tags.
- `rename_track` / `rename_tracks`, `set_favorite_tracks`, `remove_track` / `remove_tracks` (up to 100 at once, each reported on its own).

### Metadata and library

- `get_track_metadata` / `list_track_metadata` - stored, measured, and embedded details, including AI-generator signals.
- `get_library_stats` - counts, listening time, formats, covers, and top tags.
- `download_tracks` - a 24-hour ZIP link to the original files.
- `backfill_metadata` - analyze files missing current metadata.
- `set_public_base_url` - change the public origin and regenerate every track URL.
- `set_starter_tracks` - owner only: choose the tracks everyone starts with; hidden tracks and favorites are never included.

