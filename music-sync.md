# Music sync

How to run Lexi's Spotify ↔ Rekordbox music sync. Do **not** dig through old agent transcripts for this — follow this file.

## What it is

`music-sync` diffs a **Spotify playlist** against a matching **Rekordbox crate**, then builds a Bandcamp + Beatport buy/search page for anything missing.

It is **not** the DEXI DJ taxonomy guide (Feeling / Vibe / Combo / Set).

## Where it runs

| Item | Value |
|------|--------|
| Machine | Alexis's MacBook Pro (self-hosted) |
| Checkout | `~/Documents/git/music-sync` |
| Worker display name | `~/Documents/git/music-sync @ Alexis's MacBook Pro` |
| Worker id | `bba1e97b-496e-5cca-90f2-90f00fb9b39e` |
| Config | `music-sync.toml` (saved Spotify ↔ Rekordbox pairs) |
| Output | `~/Documents/git/music-sync/music-sync-output/<slug>/output/searches.html` |

This cloud `personal` repo cannot run the tool. Always spawn a worker on the Mac music-sync worker above.

## How to run (agent checklist)

When Lexi says something like "run music sync for \<name\>":

1. **Spawn** a self-hosted worker on `bba1e97b-496e-5cca-90f2-90f00fb9b39e` (music-sync checkout). Confirm with `list-self-hosted-workers` if unsure; request access only if `approved` is false.
2. On the Mac, **read** the repo README / CLI `--help` / `music-sync.toml` for the exact command — do not invent flags.
3. **Resolve the pair:**
   - Spotify playlist (name or URL Lexi gives, or search her playlists for that name)
   - Rekordbox playlist/crate with the same intent (create an empty crate if the tool needs one and it is missing)
4. **Run** the sync.
5. **Report back:**
   - Spotify playlist name + URL
   - Rekordbox playlist name
   - Counts: in crate / owned but not in crate / need to buy / total
   - Full path to `searches.html`
   - Tag mismatches or broken file paths, if any
6. **Do not** write the pair into `music-sync.toml` unless Lexi asks.

## Iteration loop

Typical follow-ups after the first run:

1. Lexi buys missing tracks (Bandcamp/Beatport via `searches.html`) and/or drags owned library tracks into the crate
2. She says she's done adding → **re-run** the same sync
3. Fix tag mismatches (wrong artist/title → false "missing") and broken paths (e.g. `~/Music/ori/...`, USB `DEXIDJSTICK`) as they come up
4. Repeat until the crate matches Spotify

## Naming notes

- Playlist names are usually the set/crate Lexi is building (e.g. `Feeling Grimey 26`, `HOVR 27`) — use her exact name, including the number.
- **HOVR** is the Berlin DJ/producer she supports ([SoundCloud](https://soundcloud.com/hovrmusic)); a playlist like `HOVR 27` is a prep crate for that artist, not the giant rekordbox **Set HOVR 2027** set (~1100+ tracks) unless she explicitly means that set.
- Example prior pair: Spotify [feeling grimey 26](https://open.spotify.com/playlist/3LL1MKPzVtmTYurfsDTZbF) → Rekordbox `Feeling Grimey 26` → output under `music-sync-output/feeling_grimey_26/`.

## Auth / secrets

Spotify (and any other) credentials live on the Mac inside the music-sync checkout or local env — not in this repo and not as chat-pasted secrets. If auth fails, say so and ask Lexi to re-auth on the Mac; never invent tokens.
