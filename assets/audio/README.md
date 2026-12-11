# Audio assets (GDD §26)

Wave B3 ships with **no audio files**: every sound is synthesized in `src/audio/` (Web Audio). Composed
stems and recorded one-shots drop in here later. `.ogg` and `.m4a` are tracked by **Git LFS**
(`.gitattributes`). Keep the whole folder **under 8 MB**.

## Music stems

Path: `music/<state>_<layer>.<ext>`. Each file is a seamless loop at the state's tempo.

| State      | When                                          | Tempo          |
|------------|-----------------------------------------------|----------------|
| `cruising` | 3/4 Chase and tactical views                  | 92–104 BPM     |
| `interior` | Car cutaway or Engine Cab                     | about 88 BPM   |
| `tension`  | Overdrive or a breakdown (brakes locked, field stop, stall, boiler fire) | about 112 BPM |
| `raid`     | Raid replay, Switchyard siege or train war    | 130 BPM        |

- **Layers:** `bed` (rhythm and drones) and `melody` (cello, harmonium, bowed metal, brass). Both layers loop together.
- **Formats:**
  - Primary: OGG with Opus (or Vorbis), `.ogg`.
  - Fallback: AAC in `.m4a`, for Safari builds without OGG.
  - Ship both under the same base name, e.g. `music/raid_bed.ogg` and `music/raid_bed.m4a`.
- **Manifest:** stems load only when they are listed in `music/manifest.json`. A state with no entry keeps the procedural sequencer:

```json
{ "states": { "cruising": ["bed", "melody"], "raid": ["bed"] } }
```

The loader is `FileStemLoader` in `src/audio/Music.ts`. It fetches the manifest once. It treats an HTML
answer as missing, because Vite serves `index.html` for unknown paths. It decodes the stems and swaps them
in for that state's sequencer, keeping the same equal-power crossfades.

## Procedural only (never shipped as files)

Continuous wind, fire crackle and the speed-scaled rail are synthesized on purpose (GDD §26).
