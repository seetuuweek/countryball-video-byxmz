<div align="center">

# 🌍 countryball-video-byxmz

**A Claude skill that turns one config into a vertical "What If X Ate 5 Neighbours?" countryball map video — 2D or Blender 3D — ready for YouTube Shorts and Instagram Reels.**

`Python` · `Pillow` · `ffmpeg` · `Kokoro TTS` · `Blender (bpy, Cycles)` · `Natural Earth` · `NASA Blue Marble`

<img src="docs/img/covers.jpg" alt="Generated covers: Serbia, Turkey, Luxembourg, Italy" width="100%">

</div>

---

## What it does

Give it a country, five neighbours and eight short lines of script. It produces a 1080×1920, ~23 s video:

- a satellite map with real borders (Natural Earth) and a camera that follows the action
- a countryball that **eats its neighbours one by one**; each conquered territory turns into the winner's flag
- "dopamine" mechanics: a **NEXT:** pill, 5 progress pips, a live km² / population counter, a crown on the finale
- text-to-speech narration (Kokoro `am_michael`), word-highlighted captions, and a closing **binary vote question** for comments
- a ready-made cover, and an Instagram "dance" mix with music underneath
- an optional **Blender 3D** render of the same story

## Gallery

### 2D storyboard (Serbia — 8 beats)

<img src="docs/img/2d-storyboard-serbia.jpg" alt="2D storyboard of the Serbia video" width="100%">

### 3D version (Blender / Cycles)

Satellite terrain, extruded countries with their flags laid on top, white borders, 3D countryballs with eyes, billboard name labels.

<img src="docs/img/3d-preview.jpg" alt="3D frames of the Serbia video" width="100%">

## How it works

```mermaid
flowchart LR
    A[spec dict<br/>country · 5 victims · 8 lines] --> B[mk2.py<br/>config generator]
    B --> C[tts_lines.py<br/>Kokoro voice-over]
    C --> D[build_eat.py<br/>preview grid]
    D --> E[render.sh<br/>YouTube mp4 + IG dance mp4]
    E --> F[make_cover.py<br/>cover.jpg]
    A -. optional .-> G[b3d_scene.py<br/>Blender 3D frames]
    G --> H[b3d_overlay.py<br/>HUD + audio mux]
    F --> I[vidIQ upload<br/>vup.sh]
    E --> I
    H --> I
```

## Quick start

```bash
# 1. install this repo as a Claude skill in your project
git clone https://github.com/seetuuweek/countryball-video-byxmz .claude/skills/countryball-video-byxmz

# 2. once per container: libs, Natural Earth polygons, Kokoro TTS models
sh .claude/skills/countryball-video-byxmz/tools/setup.sh
export CB_WORK=/path/to/workdir

# 3. copy an example spec, edit it, build
cp .claude/skills/countryball-video-byxmz/examples/mk2_run3.py $CB_WORK/my_spec.py
cd $CB_WORK && python3 my_spec.py                    # writes DIR/ with the config
cd DIR && SPEED=1.05 python3 ../tts_lines.py .       # voice-over
python3 build_eat.py . 1,3.5,6,9,12,15,18,21         # preview grid -> grid.png
sh render.sh "DIR outname"                           # final mp4s
```

Or just tell Claude what to make — `SKILL.md` carries the whole workflow, content rules and the publishing flow.

### The spec in one glance

| key | meaning |
|---|---|
| `main` | ISO3 of the hero country |
| `players` | 6 ISO3 codes (hero + 5 victims) |
| `order` | the 5 victims in eating order — the last one is the "dessert" and the biggest |
| `lines` | 8 short lines; hook ≤ 2 s, last line = binary vote question |
| `beats` | headline / emoji / stat / highlighted keywords per beat |
| `ct`, `center`, `cam` | map crop and the per-beat camera path `(t, lon, lat, zoom)` |
| `area`, `pop`, `home` | stats for the counter and each ball's home position |

## Repository layout

```
SKILL.md            the skill: setup, workflow, content rules, publish flow
engine/             2D renderer (build_eat.py, build_dance.py, flags)
tools/              mk2.py generator, render.sh, tts_lines.py, make_cover.py, vup.sh, setup.sh
examples/           ready specs: Romania, Hungary, Serbia, Turkey, Luxembourg, Italy
blender/            b3d_scene.py (Cycles scene) + b3d_overlay.py (HUD, captions, audio)
music/              dance.py + beats.npy  (the audio file itself is NOT included)
docs/img/           images used in this README
```

## Requirements

- Python 3.10+, `Pillow`, `numpy`, `ffmpeg`
- Kokoro TTS models (installed by `tools/setup.sh`)
- Natural Earth `naturalearth_lowres` shapefile (installed by `tools/setup.sh`)
- **Not included, supply yourself:** NASA Blue Marble `bmng.jpg` (21600×10800, public domain) and a track at `music/snip2.wav` (licensed music — git-ignored on purpose)
- 3D only: `pip install bpy` (Blender 5.x as a module). EEVEE needs a GPU/EGL, so the scripts use **Cycles on CPU** (~3 s/frame at 720×1280, ≈30 min per 23 s video on 4 cores)

## Known limitations

- The Blender scripts still contain hard-coded work paths (`/tmp/b3d`, scratchpad) — adjust before reuse.
- Flag PNGs for the 3D scene must be exported to `/tmp/b3d/flags/<ISO>.png` first (see `engine/flags_*.py`).
- Maps are illustrative; every video carries a *"Fictional scenario · not a forecast"* label.

## Credits

Borders © [Natural Earth](https://www.naturalearthdata.com/) · imagery: NASA Blue Marble · TTS: [Kokoro](https://github.com/hexgrad/kokoro) · built with [Claude Code](https://claude.ai/code).
