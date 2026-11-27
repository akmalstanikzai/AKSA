# AKSA Studios — Shorts Format & Theme Guide

The house style for AKSA animated YouTube Shorts / TikToks: what every episode looks, sounds and feels like, and how to make a new one with your own idea and script.

Reference episode: **"The Guy Who Could See 5 Seconds Into The Future"** (60 s), in `src/videos/future/` of the `cartoon-shorts` project.

---

## 1. The format at a glance

| | |
|---|---|
| Length | **55–62 s** (60 s ideal) |
| Frame | **9:16 vertical**, 1080x1920 at 30 fps, rendered at 1440x2560 |
| Look | Flat 2D cartoon characters with thick ink outlines inside a colourful, inked 3D world (two-tone shading, outline pass, soft depth of field) |
| Voice | A **narrator** plus **short character lines**, via ElevenLabs `eleven_v4` |
| Sound | Original score that changes with each act, layered sound effects, music ducked under every line, real silence at the key moments |
| Captions | Big word-by-word captions, current word highlighted yellow |
| Ending | A twist punchline, then a **smash cut to black** on a sound hit, then the AKSA STUDIOS logo |
| Loudness | −14 LUFS final (YouTube Shorts standard) |

**The one rule: every second has to earn its place.** No intros, no "hey guys", no waiting.

---

## 2. Story formula (60 s)

Every AKSA short follows five acts. The timings below are a guide, so stretch or shrink them to fit the script.

| Act | Time | Job | Example (Tick) |
|---|---|---|---|
| **1. HOOK** | 0–7 s | Danger or mystery **in the first 1.5 s**. Freeze or slow the moment, then state the premise in one narrator line. | Piano falling on his head → time freezes → "This guy can see five seconds into the future." |
| **2. POWER / SETUP** | 7–20 s | Quick montage of 3 examples, each funnier than the last. The narrator builds him up. | Car splash, football, flowerpot ("moves two centimetres") → "He was basically… unstoppable." |
| **3. PROBLEM** | 20–34 s | New place, everyday object, and the power or plan starts failing. Repeat the failure, a little faster each time. | The coffee cup: every dodge still ends with coffee on his face. |
| **4. REVELATION** | 34–49 s | Panic, then one big visual idea, then **stillness** and the narrator's dry line. | 3x3 grid of "every possible future", then "…except the one where he simply puts the cup down." |
| **5. PUNCHLINE** | 49–60 s | Calm, false victory, then the universe gets him anyway. Slow motion, look to camera, one whispered line, smash cut. | Waiter bumps the counter → cup flies in slow-mo → "…seriously?" → BLACK + SPLASH. |

**Script rules:**
- The premise is one sentence a 12-year-old gets instantly.
- The narrator says **at most ~5 lines**. The pictures carry the rest.
- Character lines are **1–3 words** ("heh.", "No no no!", "…seriously?").
- Use a rule of three: build, build, break.
- Leave **0.5–1.5 s of silence** right before the punchline line.
- The last line is understated. The joke is the picture plus the cut, not the explanation.

---

## 3. Visual theme

### Characters
- **Construction:** big bean head (~0.5 m), proportions 1 head : 1.1 torso : 1.4 legs, thin ink limbs, dot hands, thick dark outlines, simple dot or ring eyes. Expressions do the acting.
- **Every main character gets one signature detail** that reads from far away, plus one colour that is "theirs".
- **Expressions available:** neutral, smile, smile_closed (smug), laugh, nervous, shock, dazed, pained, whistle, and talking mouth flaps.

**Recurring lead: TICK** (use him, or design a new lead the same way)

| Part | Spec |
|---|---|
| Hoodie | teal `#26a69a`, hood `#1f8f84`, yellow strings `#ffd84a` |
| Jeans | navy `#2f3b5c` |
| Sneakers | white `#f4f1ea` |
| Hair | black `#1f1a24` with a **clock-hand cowlick** |
| Accessory | **oversized gold watch** `#f2c230` on the left wrist |
| Power tell | eyes ring **cyan `#38e8ff`** before he sees the future |
| Personality | smug, unbothered, economical moves, panics BIG |

The character reference sheet is the `TickSheet` composition.

### Worlds
- Bright, saturated, friendly places: city street, café, school, alley.
- Daylight is warm white. Interiors are golden with lamp glow.
- Fill each set with props and life: cars, pedestrians, customers, shelves, signs.
- **Use a new set for every episode.** Don't reuse the last episode's place.

### Camera grammar
- **Low-angle wide** for danger and for hero moments.
- **Bullet-time orbit** for freezes and big reveals.
- **Slow push-in** on the narrator's important lines.
- **Close-ups** for reactions; the face fills about 40% of the frame (eyes at 1.44 m in world units).
- **Hard cuts** for comedy. Use a **whip-pan with streak blur** to change location.
- **Camera shake** on impacts.
- **Slow motion with black letterbox bars** for the final beat.

### Signature effects (the AKSA toolkit)

| Effect | Look | When to use |
|---|---|---|
| Time freeze | Steel-blue desaturated picture, frozen dust, shock ring | The hook |
| Countdown | Glowing cyan digits in a clock ring | Tension |
| Vision / flash-forward | Desaturated, cyan border, scanlines, "▶▶ +5 SEC" tag, flash in and glitch out | Showing what *would* happen |
| Impact frame | 2 inverted frames, then a white flash | Big hits |
| Callout graphic | Bold yellow label with measurement lines (e.g. "2 cm") | Visual jokes |
| Grid of possibilities | 3x3 panels with neon frames | The "all options fail" beat |
| Smash cut to black | Hard black, drips, then the logo | The end, always |

### Captions
- **Font and style:** Arial Black, 64 px for the narrator (white) and 70 px for characters (yellow italic). 12 px black outline plus drop shadow. The current word turns yellow `#ffe14a` and scales up 1.12x.
- **Position:** y = 1500 of 1920, which stays above the YouTube UI. Move them up during full-screen effects.
- One phrase on screen at a time. No captions on the black ending.

### Brand palette

| Role | Colour |
|---|---|
| AKSA teal | `#26a69a` |
| Future cyan | `#38e8ff` / `#5ff0ff` |
| Caption yellow | `#ffe14a` |
| Ink | `#141014` |
| Cream | `#f4efe8` |
| Logo | white "AKSA" with letter-spacing 26, cyan "STUDIOS" below |

---

## 4. Voice direction (ElevenLabs)

| Role | Voice used | Direction |
|---|---|---|
| Narrator | **Mark Vale – Deep Storyteller** (`PXMcl9zGUnc9w7DofLWk`) | Deep, cinematic, intriguing at the start, building through the middle, **dry and deadpan** on the punchline |
| Lead (Tick) | **Fred – American Expressive** (`JCximIiPMHAOqROSJifl`) | Young, smug, natural; big panic; whispered final line |
| Others | e.g. Sheldon (quirky) or Rex Thunder (deep tough guy) | Pick by contrast with the lead |

**How to generate:**
- Model `eleven_v4`, with direction tags in brackets:
  - `[low, intriguing, cinematic] This guy... can see five seconds into the future.`
  - `[dry, deadpan, perfect comedic timing] ...except the one where he simply puts the cup down.`
  - `[whispering, utterly defeated, deadpan] ...Seriously?`
- Generate 2 takes per line and pick the one with the cleanest pauses.
- **Measure each clip's length and pauses before timing the animation.** The animation is timed to the voice, never the other way round.

---

## 5. Sound & music

The music follows the five acts:

| Act | Music |
|---|---|
| Hook | Loud fast ticking from black, mystery pad, a crystal chime plus a sub boom on the freeze |
| Montage | Playful groove (120 bpm, major key), brass stabs on the big moments |
| Problem | Pizzicato that tightens as the hero keeps failing; it drops to a drone plus a clock on the narrator's line |
| Revelation | Frantic snare roll and stabs, then a big brass "BWAAM" on the visual reveal, then **near silence** |
| Punchline | A tiny proud fanfare, then a slow-motion choir pad and heartbeat, then a **massive hit on the cut to black**, then a small logo sting |

**Mix rules:**
- Duck music and ambience **−11 dB** and sound effects **−5 dB** under every spoken line.
- Every effect is synced to an on-screen action. No random sounds.
- Layer the big hits: boom + crash + debris.
- Bed level is about −20 LUFS before the final mix; the render adds voices, then a `loudnorm` pass brings the final to −14 LUFS.

---

## 6. Making a new episode (pipeline)

The project is Remotion 4 + three.js (`cartoon-shorts`). Use the Tick episode as the template.

1. **Write the script** using the five-act formula, with narrator lines and character lines marked.
2. **Copy** `src/videos/future/` to `src/videos/<episode>/` and register a new `<Composition>` in `src/Root.tsx` (1800 frames, 1080x1920, 30 fps).
3. **Generate the voices** in ElevenLabs (section 4). Note each clip's length and speech spans.
4. **Edit `story.ts`:**
   - `T`: the master timeline of action beats.
   - `VOX`: the voice clips (file, start time, gain).
   - `CAPS`: the captions, placed on the measured speech spans.
   - `heroAt()`: poses, expressions and props over time.
   - `KEYS`: the camera shots and cuts.
   - Effect windows, e.g. `VISIONS`.
5. **Edit `world.ts`** to build the new set, and **`cast.ts`** for the cast, props and effects.
6. **Edit `Future.tsx`** (rename it) to keep, drop or adapt the overlays: freeze, countdown, vision HUD, callouts, grid, captions, ending.
7. **Sound:** copy `future-short/score_audio.py`, retime it to the new `T` and speech spans, and run it to produce `public/<episode>/score.wav`.
8. **Voices:** list the clip URLs in `<episode>-short/voices.txt`. `get-voices.ps1` downloads them into `public/<episode>/voices/`.
9. **Check stills** with `COMP=<Comp> node scripts/bridge-stills.mjs /tmp/out/f <frames> 0.3`, then make contact sheets with `scripts/sheet.py`. Check every scene.
10. **Render on Windows** with a copy of `render-future.bat`. It installs, downloads the voices, renders at 1440x2560 and runs the −14 LUFS pass.

**Pitfalls we already hit:**
- Keep `@react-three/postprocessing` at **3.0.4**; newer versions render blank.
- Render scale must be `1.3333333333333333`, not 1.33.
- ElevenLabs signed links **expire** (about a day). Download the voices first.
- Close-up camera distances are ~2 m at fov 30–34. Closer than that and the head fills the frame.
- Captions at y 1500. Keep faces above them.

---

## 7. Quality checklist (before upload)

- [ ] Something dangerous or strange happens within **1.5 s**.
- [ ] The premise is clear on mute, from the pictures plus captions.
- [ ] Each beat escalates. Nothing repeats without getting faster or bigger.
- [ ] At least one moment of **stillness or silence** before the punchline.
- [ ] Every character looks identical across all shots.
- [ ] Voices are clear over the music. Captions are in sync and readable on a phone.
- [ ] The ending lands: twist, look to camera, smash cut, AKSA logo.
- [ ] The file is 60 s (±2), 9:16, H.264, −14 LUFS.

---

## 8. Script template

```
TITLE: <short, curiosity-driven, under 50 characters>
PREMISE (1 sentence): <the hook a 12-year-old gets instantly>
LEAD: <Tick, or a new character: signature detail + colour>
SETS: <set A (hook + setup)>, <set B (problem + punchline)>

1. HOOK (0-7 s)
   PICTURE: <danger/mystery in first 1.5 s>   FX: <freeze / slow-mo / countdown>
   NARRATOR: "<premise line>"
   LEAD: "<1-3 words>"

2. POWER / SETUP (7-20 s)
   BEAT A: <example 1>   BEAT B: <example 2>   BEAT C: <example 3, funniest>
   NARRATOR: "<builds him up>"

3. PROBLEM (20-34 s)
   PICTURE: <new place, everyday object, plan fails, repeat x3 faster>
   NARRATOR: "But there was one tiny problem..."

4. REVELATION (34-49 s)
   PICTURE: <panic -> one big visual idea -> stillness>
   NARRATOR: "<the realisation>"   (pause)   "<dry punch line>"

5. PUNCHLINE (49-60 s)
   PICTURE: <calm -> false victory -> universe strikes -> slow-mo -> look to camera>
   LEAD (whisper): "<1-2 words>"
   SMASH CUT TO BLACK + <sound>.  AKSA STUDIOS.
```
