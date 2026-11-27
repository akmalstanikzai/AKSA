# AKSA Studios — Animated Shorts Pipeline

A code-only pipeline for 55–62 s vertical cartoon shorts (YouTube Shorts / TikTok). The look is flat inked 2D characters in a 3D toon world. Each video is a **Remotion** composition rendered with **three.js**. Music and SFX are synthesized in **Python**. Voices come from **ElevenLabs**.

- **House style and story format:** [`AKSA-THEME.md`](AKSA-THEME.md). Read it before writing a new episode.
- **Reference episode:** *The Guy Who Could See 5 Seconds Into The Future*. Composition `FutureShort`, code in `src/videos/future/`.

Originally built from <https://github.com/mromidev/claude-animated-shorts> and extended (see [`SETUP.md`](SETUP.md) for the original notes).

---

## Quick start (AI agents read this first)

```bash
npm install                                   # Node 18+ (tested on 22); versions pinned
pip install numpy scipy pillow                # Python 3.10+ for the audio scripts
npx tsc --noEmit -p .                         # must pass before rendering
COMP=FutureShort node scripts/bridge-stills.mjs /tmp/stills/f 30,500,1700 0.3   # QC stills
python3 scripts/sheet.py /tmp/stills/sheet.jpg /tmp/stills/f*.jpg              # contact sheet, then LOOK at it
python3 future-short/score_audio.py           # -> public/future/score.wav
npx remotion render src/index.ts FutureShort out/future/raw.mp4 --codec h264 --crf 17 --scale 1.3333333333333333
```

**Rules that save hours:**
1. **Pin `@react-three/postprocessing` to `3.0.4`.** 3.2.x renders a blank sky-blue frame inside Remotion's `ThreeCanvas`.
2. **Use `--scale 1.3333333333333333` (all 16 digits)** for 1440x2560 output. `1.3333` gives an odd height (2559.9) and Windows renders fail.
3. **Everything is a pure function of time.** Poses, cameras and effects are computed from `t = frame / 30`. There's no state between frames, so any frame renders independently.
4. **Time the animation to the voice, never the reverse.** Measure each voice clip's real length and pauses first.
5. **Verify visually.** After any change, render stills of every affected scene, build a contact sheet and look at it. Typecheck alone proves nothing about framing.
6. **Don't commit large binaries.** That means `node_modules/`, `out/`, `remotion-tmp/`, rendered video and downloaded voice mp3s.
7. **Never publish `references/`.** It's study material only.

---

## Requirements

| Tool | Version | Used for |
|---|---|---|
| Node.js | 18+ (tested 22.x) | Remotion, three.js, TypeScript |
| npm | bundled with Node | install |
| Python | 3.10+ (tested 3.13) | music / SFX synthesis |
| numpy, scipy, pillow | numpy 2.x, scipy 1.x | DSP, contact sheets |
| Chrome / Chromium | Linux: `/usr/bin/google-chrome` (or `CHROME_PATH`); Win/Mac: Remotion downloads its own | headless rendering |
| ffmpeg | optional; Remotion bundles one (`npx remotion ffmpeg`) | loudness pass, muxing |
| ElevenLabs account | — | voices (narrator + characters) |
| Blender 5.3 | optional | experimental 3D test (`tick3d/`), not part of the main pipeline |

### npm dependencies (pinned in `package.json`)

| Package | Version | Role |
|---|---|---|
| `remotion`, `@remotion/cli`, `@remotion/bundler`, `@remotion/renderer` | ^4.0.547 | video framework, render, bundling |
| `@remotion/three` | ^4.0.547 | `ThreeCanvas` (three.js inside Remotion) |
| `three` | ^0.187.0 | 3D world |
| `@react-three/fiber` | ^9.8.2 | React renderer for three.js |
| `@react-three/postprocessing` | **3.0.4 (exact)** | effect composer (ink, lens blur, grade) |
| `postprocessing` | ^6.39.6 | effect passes |
| `react`, `react-dom` | ^19.3.1 | UI |
| `typescript`, `@types/react`, `@types/three` | dev | typechecking |

### GPU / platform

`remotion.config.ts` and `scripts/bridge-stills.mjs` pick the backend automatically:

| Platform | Browser | GL backend | Speed |
|---|---|---|---|
| Linux / cloud | system Chrome | `swangle` (CPU SwiftShader) | ~3 s per frame |
| Windows / Mac | Remotion's own browser | `angle` (GPU) | fast |

Override with the environment variables `CHROME_PATH` and `REMOTION_GL=angle|swangle`.

---

## Project layout

```
cartoon-shorts/
├─ README.md                 this file
├─ AKSA-THEME.md             house style, 5-act story formula, effects, captions, voices, sound, QC checklist
├─ SETUP.md                  original pipeline notes (from the source repo)
├─ AGENTS.md / CLAUDE.md     pointers for Codex / Claude Code agents
├─ package.json  tsconfig.json  remotion.config.ts
├─ src/
│  ├─ index.ts               Remotion entry (registerRoot)
│  ├─ Root.tsx               registers every composition (1080x1920, 30 fps)
│  ├─ sandboxes/             look-dev sandboxes
│  └─ videos/
│     ├─ future/             ★ reference episode (copy this for new episodes)
│     ├─ alley/              "Never Underestimate Fruits"
│     ├─ school/  loop/      perfect-loop prototypes (Paper Plane, The Hat)
│     ├─ ned/                Ned the Inspector ep 1
│     └─ bridge/             original example from the source repo
├─ public/<episode>/         runtime assets: score.wav, voices/*.mp3 (downloaded), textures
├─ <episode>-short/          per-episode audio script + voice list (future-short/, alley-short/, ...)
├─ bridge-short/audio/       shared Python DSP kit: dsp.py, instruments.py, sfx_gen.py, ...
├─ scripts/                  bridge-stills.mjs (stills), sheet.py (contact sheets), short_qa.py, ...
└─ references/               style bible, reference frames, reports (study only, never publish)
```

### Inside an episode folder (`src/videos/future/`)

| File | Role |
|---|---|
| `story.ts` | **The script in code.** Master timeline `T`, voice clips `VOX`, captions `CAPS`, hero poses `heroAt(t)`, prop paths, effect windows (`VISIONS`, freeze), camera `KEYS` / `camAt(f)` |
| `world.ts` | The sets (three.js geometry, painted canvas textures, lights) and per-frame `update()`: camera, lights, props, cast placement |
| `cast.ts` | Characters (`Outfit`s such as `TICK_O`), `stage(t)`, which returns every character card and effect for the frame, prop/effect drawings |
| `toon.ts` | Canvas character renderer: `bodyFront` / `bodySide`, expressions, props, cowlick / watch / hood / glow / coffee features |
| `Future.tsx` | Composition: 3D `ShotView` + post (ink, lens blur, grade) + overlays (freeze, countdown, vision HUD, callouts, grid, captions, ending) + audio tracks |
| `Sheet.tsx` | Character reference sheet (composition `TickSheet`) |
| `ink.ts` `shade.ts` `cardshade.ts` `grade.ts` `lensblur.ts` `lights.ts` `paint.ts` `build.ts` | Shared look: outline pass, two-tone shading, colour grade, depth of field, light presets, canvas textures, material cache |

### Compositions (`src/Root.tsx`)

| ID | Length | What |
|---|---|---|
| `FutureShort` | 1800 f (60 s) | ★ The Guy Who Could See 5 Seconds Into The Future |
| `TickSheet` | 1 f | Tick character reference sheet |
| `AlleyShort` | 1860 f | Never Underestimate Fruits |
| `SchoolShort` / `LoopShort` | 450 f | 15 s perfect loops |
| `NedShort` | 1860 f | Ned ep 1 |
| `BridgeShort` | 2025 f | original example |

---

## Making a new episode

Follow the format in `AKSA-THEME.md` (5 acts, ≤5 narrator lines, 1–3-word character lines, smash cut to black).

1. **Script:** fill in the template at the end of `AKSA-THEME.md`.
2. **Scaffold:** `cp -r src/videos/future src/videos/<ep>`. Rename `Future.tsx` and the `FutureShort` export, then register a `<Composition>` in `src/Root.tsx` (1080x1920, 30 fps, `durationInFrames` = seconds × 30).
3. **Voices (ElevenLabs):**
   - Model `eleven_v4` with bracket direction tags, e.g. `[dry, deadpan] ...except the one where he simply puts the cup down.`
   - House voices:

     | Role | Voice | ID |
     |---|---|---|
     | Narrator | Mark Vale | `PXMcl9zGUnc9w7DofLWk` |
     | Tick | Fred | `JCximIiPMHAOqROSJifl` |

   - Measure every clip's duration and speech spans (for example with Web Audio `decodeAudioData` plus an RMS envelope).
   - Put the clip URLs in `<ep>-short/voices.txt` as `name URL`, one per line. `get-voices.ps1` (Windows) downloads them to `public/<ep>/voices/<name>.mp3`.
   - **Signed ElevenLabs links expire within about a day**, so download the files promptly and keep them.
4. **`story.ts`:**
   - Retime `T` to the measured voice.
   - Set `VOX` start times so the speech lands on the beat, and the gains (narrator clips often need 2–3.5x).
   - Place `CAPS` on the measured speech spans.
   - Write `heroAt(t)` and the camera `KEYS`.
5. **`world.ts` / `cast.ts`:** build a new set (don't reuse the last episode's place), the cast and the props/effects.
6. **Overlays:** keep, drop or adapt the effects in the composition file.
7. **Audio:**
   - Copy `future-short/score_audio.py` and update its timeline constants and `SPEECH` spans.
   - Running it writes `public/<ep>/score.wav`: a bed at about −20 LUFS, ducked −11 dB (music) and −5 dB (SFX) under speech.
8. **QC:**
   - `npx tsc --noEmit -p .`
   - Render stills of every scene (`COMP=<Id> node scripts/bridge-stills.mjs <prefix> <frames> 0.3`) and make contact sheets with `scripts/sheet.py`.
   - Check framing, captions (y 1500, faces above), character consistency and readability on a phone.
9. **Render:** see below.

### Camera and framing facts
- Character cards are 2.16 m tall. **Tick's eyes are at 1.44 m.** Frame faces at that height.
- **Close-ups:** about 2 m from the face at fov 30–34. Any closer and the head fills the frame.
- In the café set, keep cameras out of the counter volume (x 96.8–103.4, z −2.05 to −1.3, below y 1.05).

---

## Rendering

### Windows (the main render machine)

`render-future.bat` (sits next to `cartoon-shorts.zip`) does everything:
1. Installs Node with winget if it's missing.
2. Unpacks the project to `%USERPROFILE%\cartoon-shorts`.
3. Runs `npm install`.
4. Downloads the voices.
5. Renders `FutureShort` at 1440x2560 with GPU `angle`.
6. Runs a loudness pass to −14 LUFS.

Output: `%USERPROFILE%\cartoon-shorts\out\future\the_guy_who_could_see_5_seconds.mp4`

The core commands it runs:
```bat
npx remotion render src/index.ts FutureShort out\future\future_raw.mp4 --codec h264 --crf 17 --scale 1.3333333333333333 --gl=angle
npx remotion ffmpeg -y -i out\future\future_raw.mp4 -c:v copy -af loudnorm=I=-14:TP=-1.5:LRA=11 -ar 48000 -c:a aac -b:a 256k out\future\final.mp4
```

### Linux / cloud
```bash
REMOTION_TMP=/big/disk/remotion-tmp npx remotion render src/index.ts FutureShort out/future/raw.mp4 --codec h264 --crf 17 --scale 1.3333333333333333
```
This is CPU-only and slow (~3 s per frame). Use stills for QC and render the final on a GPU machine.

### Studio (live preview)
```bash
npm run studio
```

---

## Audio kit (`bridge-short/audio/`)

| Module | Contents |
|---|---|
| `dsp.py` | `SR`, `ns`, `tt`, filters (`lp`, `hp`, `bp`), `pan`, `place`, `fades`, `make_ir` / `convolve_st` (reverb), `integrated` / `momentary` (LUFS), `read_wav` / `write_wav` |
| `instruments.py` | `pluck`, `glock`, `brass(kind=stab/horn)`, `pad`, `timpani`, `snare`, `snare_roll`, `brush`, `cymbal`, `triangle`, `m2f` |
| `sfx_gen.py` | `whoosh`, `splash_big`, `clink`, `wood_crack`, `rattle`, `breeze`, `crickets`, `stroll_step`, ... |

Each episode script imports these by path (`sys.path.insert(0, "../bridge-short/audio")`), then writes a stereo 48 kHz WAV.

---

## Pitfalls already solved

| Symptom | Fix |
|---|---|
| Blank sky-blue frames | `@react-three/postprocessing` must be 3.0.4; build the EffectComposer children as an array |
| Windows render error "height 2559.93" | use `--scale 1.3333333333333333` |
| Big splash effect invisible | `fxSplash` draws on an 800x800 canvas; request `cw: 800, ch: 800` |
| Faces cut off / head fills the frame | the eyes are at 1.44 m, not 1.6; pull close-ups back to ~2 m |
| Voice buried under music | duck the bed (−11 dB music, −5 dB SFX), then normalize the final mix to −14 LUFS |
| Voice links stop working | ElevenLabs signed URLs expire; re-fetch the generation or keep the downloaded mp3s |
| Linux render very slow | expected (SwiftShader); render the final on a GPU PC |

---

## For AI agents (Claude Code, Codex, etc.)

- **Read first:** `AKSA-THEME.md` (style + story rules), then `src/videos/future/story.ts` (how a script becomes code).
- **Work loop:** edit → `npx tsc --noEmit -p .` → stills of the affected frames → contact sheet → look at it → fix → repeat. Don't call a change done without seeing the frames.
- **Keep it deterministic.** No `Math.random()` or `Date` in render code; use the seeded helpers (`hash`, seeded `rng`).
- **Keep timing data in one place.** `story.ts` `T` is the source of truth; the audio script mirrors those constants and must be updated with them.
- **Don't change pinned versions** without a full stills check. React-three postprocessing especially.
- **Ask before you:** delete episodes, change the house voices, reuse a previous set, or publish anything from `references/`.
- **Voices:** no real-person voice clones. Use ElevenLabs library voices (or designed voices) and record the voice IDs in `story.ts`.
- **Credentials:** never commit API keys or ElevenLabs signed URLs meant to stay private. `voices.txt` links expire anyway.
