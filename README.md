# Movie Filter

Mutes profanity and cuts flagged scenes from your own media files, precisely, and proves
it worked.

Built for a Plex library on Unraid. Runs as a Docker container with a web UI.

## Why it exists

VidAngel's filter data gives approximate timings — `start_approx` values are quantised to
**6-second buckets**, and the word can sit anywhere from −0.7 s to +3.0 s from its bucket.
Applying those timings directly clips half a syllable, or misses the word entirely.

This tool treats the bucket as nothing more than a *search hint*. It finds the word in
your own audio with Whisper, refines the boundaries against audio energy, snaps them to
frame boundaries, then **renders the mute and re-checks that the word is actually gone**.

It also scans the whole track against your own word list, which routinely finds words no
tag-set covers.

## What it does

- **Library browser** over your media shares, showing filter status and whether a
  VidAngel tag-set is available for each title.
- **Word-accurate audio mutes** — located, verified, and iteratively tightened until the
  target is inaudible and neighbouring dialogue survives.
- **Full-track discovery scan** against an editable word list. Hits nothing covers are
  held for review, never muted silently.
- **Interactive review** — hear each hit in context, then mute or skip. Decisions are
  remembered.
- **Video cuts** snapped to real shot boundaries via scene detection.
- **Original always archived** before anything is written.
- **A report per run**: every incident, its drift from the bucket, verification status,
  and what needs your attention.

## Audio quality

Muting requires decoding and re-encoding — `-c:a copy` cannot apply a filter. Three
modes, per run:

| mode | what it does | cost |
|---|---|---|
| **splice** (default) | Re-encodes **only the frames overlapping a mute**; everything else is copied byte-for-byte | size-neutral (+600 KB on a 1.45 GB episode) |
| **same** | Re-encodes the whole track to the source codec | size-neutral, ~166 dB PSNR (inaudible) |
| **lossless** | FLAC | bit-exact, ~1.84× the audio size |

`splice` requires a same-codec encoder for the muted frames, so **DTS-HD MA, DTS:X and
TrueHD/Atmos automatically fall back to FLAC** — ffmpeg's `dca` encoder only emits the
lossy DTS core, and one audio stream cannot change codec mid-file.

**Atmos and DTS:X object metadata cannot survive filtering at all.** Muting needs PCM,
and nothing can rebuild the objects. For those titles the choice is a filtered 7.1 track
or an unfiltered one with Atmos.

## Nudity filter

Off by default. Tick **Scan video for nudity** when starting a run, optionally limited
to a time window.

1. **Detect.** Frames are sampled at 1 fps and classified by NudeNet. Only exposed-nudity
   classes count; benign ones (feet, belly, armpits, anything covered) are ignored, so
   beach and gym scenes are not flagged. Hits under 0.35 confidence are dropped, and
   hits within 3 s of each other are merged into a range. A range needs at least two hits,
   which rejects one-frame false alarms.
2. **Review.** Detected ranges are never cut automatically. Each one is listed under
   `nudity.pending_review` in the run report until it gets a cut or skip decision, and the
   decision is remembered for that title. The web UI has no review screen for these yet:
   approve a range with `POST /api/review` (`word: "__nudity__"`, `action: "mute"` to cut,
   `"skip"` to keep), then re-run the title.
3. **Cut.** Approved ranges are padded and snapped outward to the nearest shot boundaries,
   so the whole scene goes rather than a fragment of it. Sampling reports a scene as
   starting later than it really does, so the pad is `(min_hits + 2) / fps` (4 s at the
   defaults). The ranges are then removed from the video and audio in the same render
   pass as the mutes.
4. **Verify.** The rendered file is re-scanned at 4 fps around each join. If anything is
   still detected there, the run reports it as not clean.

## Running it

```bash
docker compose up -d          # local dev; then open http://<host>:8080
```

Deploying to the Unraid server uses `docker-compose.deploy.yml`, which publishes **8181**
rather than 8080 — qBittorrent already owns 8080 there, and the collision fails at `up`.
The live instance is `http://192.168.50.31:8181`.

Or directly:

```bash
docker run -d --name movie-filter --gpus all -p 8080:8000 \
  -v /mnt/user/media:/media \
  -v /mnt/user/appdata/movie-filter:/data \
  movie-filter
```

GPU is optional — Whisper falls back to CPU at roughly 10–20× slower. Check
`/api/health` to see which device it actually got.

## VidAngel tag-sets

The server cannot fetch them: the API is tied to your logged-in account. Open
`https://api.vidangel.com/api/bff/tag-sets/<id>/` in your browser and paste the JSON into
the **Tag-sets** tab. It is cached and matched to titles by name.

Tag-sets are **optional**. They contribute category taxonomy (`profanity` vs `blasphemy`
vs `language_sexual`) and video-scene locations, which the word list cannot express. For
audio words alone, the word-list scan is more complete.

## Local development

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m uvicorn app.main:app --reload
```

The command-line pipeline works standalone too:

```powershell
.venv\Scripts\python tools\run_filter.py <video> <tagset.json> `
    --quality splice --out filtered.mkv --archive original.mkv
```

## Notes

- `STATUS.md` — current state, verified results, and hard-won lessons worth not
  relearning.
- `DESIGN.md` — measurements behind the design decisions.
- `CLAUDE.md` — repo map and the constraints that are easy to break when changing code.
