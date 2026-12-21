# OpenBot Video-Editing Handoff Guide

**Version 1.0 · 21 Dec 2026 · Owner: Rishi Pratap Singh**

> **You are an AI agent (Claude Code, Codex, Cursor, a desktop app, anything).**
> Rishi has given you this guide while you build, or after you built, a video-editing
> system with him (a "style", "pipeline", "studio", "skill"…).
> Your job is to package that system so that **OpenBot Main**, an AI agent on a
> remote headless Linux server, can run it, reproduce it, and tweak it for Rishi
> **without asking him to re-explain anything**.
>
> Read this whole file before you start packaging. Follow it literally. Where it says
> MUST, there is no flexibility. If a rule conflicts with what Rishi tells you in your
> session, Rishi wins, and you write the conflict down in `HANDOFF.md → Deviations`.

---

## Contents

0. [How this works (the 60-second version)](#0-how-this-works)
1. [The target machine: what OpenBot has and does not have](#1-the-target-machine)
2. [Tool translation: replacing tools OpenBot cannot run](#2-tool-translation)
3. [Golden rules](#3-golden-rules)
4. [Required repo layout](#4-required-repo-layout)
5. [The pipeline contract (stages, inputs, outputs, file formats)](#5-the-pipeline-contract)
6. [Output specs (video, audio, captions, safe zones)](#6-output-specs)
7. [Assets: fonts, colours, images, SFX, music, LUTs](#7-assets)
8. [Capturing taste: the part that matters most](#8-capturing-taste)
9. [The Tweak Map (how OpenBot changes things on request)](#9-the-tweak-map)
10. [Verification: proving it works on OpenBot's machine](#10-verification)
11. [Pushing the handoff to GitHub](#11-pushing-to-github)
12. [What OpenBot does after you push (receiving side)](#12-receiving-side)
13. [Final checklist](#13-final-checklist)
14. [Templates](#14-templates)

---

## 0. How this works

```
 Rishi + you (any AI, any machine)          GitHub (private)                OpenBot Main (Linux server)
 ───────────────────────────────           ─────────────────               ───────────────────────────
 1. Build/refine the edit style   ──push──▶ openbot-edit-<slug>  ──clone──▶ setup.sh → verify.sh
 2. Package it with THIS guide              (code + assets + taste)          → runs fixture → compares
 3. Run self-checks                         + entry in the hub               → edits Rishi's real clips
 4. Push + register                           registry (REGISTRY.md)         → tweaks on request
```

* **One editing system = one private GitHub repo** named `openbot-edit-<slug>`
  (for example `openbot-edit-rishi-talking-head`, `openbot-edit-faceless-explainer`).
* The hub repo **`singhrishipratap62-dot/openbot-edit-handoffs`** holds this guide and
  `REGISTRY.md`, a list of every handoff repo. You add one line there when you finish.
* Everything OpenBot needs **must be inside the handoff repo**: code, fonts, images,
  sound effects, music, colour palette, LUTs, prompts, reference frames, feedback logs,
  one test project with its expected output. If it only lives on Rishi's Mac, an SSD,
  or in your chat memory, **OpenBot does not have it.**

---

## 1. The target machine

OpenBot runs on a remote server. Assume **nothing else**.

| Fact | Value | What it means for you |
|---|---|---|
| OS | Ubuntu 24.04 LTS | Linux paths, Bash, no macOS frameworks |
| CPU | **ARM64 (aarch64)**, 4 cores | No x86-only binaries. Ship ARM64 or source builds only. |
| RAM | 23 GB | Fine for 1080p; don't load whole 4K files into Python memory |
| GPU | **None** | No CUDA, no NVENC/VideoToolbox, no GPU AI models |
| Display | **None (headless)** | No GUI apps, no clicking, no screen recording |
| Free disk | ~30 GB | Clean temp files after each job; don't keep 10 GB of renders |
| Network | Yes | Can `pip`/`npm`/`uv` install at setup time |
| Time zone of Rishi | IST (UTC+05:30) | Use IST for anything time-related in docs |

### 1.1 Installed and proven (used in production by other OpenBot pipelines)

| Tool | Version on server | Notes |
|---|---|---|
| **FFmpeg / FFprobe** | 7.0.2 static | libx264, libx265, VP9, ProRes, AAC, MP3; filters incl. `subtitles`/`ass` (libass), `drawtext`, `overlay`, `xfade`, `zoompan`, `lut3d`, `chromakey`, `colorkey`, `loudnorm`, `sidechaincompress` |
| **Node.js** | 26.x | npm/npx available |
| **Playwright + headless Chromium** | headless-shell build 1259 | Render HTML/CSS/JS/SVG/Canvas frames to images or video. **This is the motion-graphics engine.** |
| **Python** | 3.12 system; 3.14 via `uv` | Use a venv (`uv venv`); system Python has no extra packages |
| **uv** | 0.13 | Fast venv + pip |
| **ImageMagick** | 6.9 (`convert`, not `magick`) | Use the v6 command names |
| **Tesseract OCR** | 5.3.4 (`eng`) | Reading text off frames for QC. *Not* the Tesseract video editor. |
| **Fontconfig** | yes | Fonts installed system-wide: DejaVu, Inter, Inter Display, JetBrains Mono. **Ship your own fonts anyway** (see §7.1). |
| **git + Git LFS** | git 2.x, LFS 3.6 | Large media via LFS works |
| **yt-dlp** | yes | Downloading reference videos |
| **flock, bash, coreutils** | yes | |

### 1.2 Connected services OpenBot can call (no keys needed in your repo)

| Service | Use for | Rule |
|---|---|---|
| **ElevenLabs** | Speech-to-text with **word-level timestamps** (Scribe), TTS voices, sound-effect generation | Never commit a key. Write *what* you call (model, params); OpenBot supplies the auth. |
| **Google Drive** | Getting Rishi's raw clips in, delivering rough cuts and finals | Write the folder names you used; no tokens |
| **Google Sheets / Notion / Gmail** | Logs, calendars | Optional |

### 1.3 Not available. Do not depend on these.

* Adobe **Premiere Pro, After Effects**, Photoshop, Illustrator (GUI apps, Mac/Windows)
* **DaVinci Resolve, Final Cut Pro, CapCut, Descript, Canva** apps
* The **Tesseract video editor** (x86-only Linux build; server is ARM)
* **Premiere MCP / AE scripting bridges** (need the desktop app running)
* macOS-only things: `say`, AppleScript, Shortcuts, Core Image, VideoToolbox, `afconvert`, Keynote
* Anything needing a **GPU** (local Stable Diffusion/Flux, local video generation, GPU Whisper)
* **Local Whisper** is possible on CPU but slow. Prefer ElevenLabs Scribe.
* Paid SaaS that OpenBot is not signed in to (Runway, Pika, Submagic, Opus Clip…), unless
  Rishi explicitly connects it. If your system used one, see §2.

---

## 2. Tool translation

If the system you built uses a tool from §1.3, you **must** either replace it with a
§1.1 equivalent **before** pushing, or (if you can't do it well) document exactly what it
did so OpenBot can replace it. Never silently drop a step.

| If you used… | Replace with (on OpenBot) | How |
|---|---|---|
| Premiere / Final Cut / Resolve timeline | **EDL JSON + FFmpeg** | Express every cut as `{src, in, out}` in `edl.json` (§5.3); `ffmpeg` concat/trim |
| After Effects motion graphics | **HTML/CSS/JS rendered by Playwright** | One HTML scene per graphic, driven by a `t` (time) parameter; capture frames → `ffmpeg` |
| AE expressions / keyframes | JS easing functions in the scene file | Keep the exact curves (cubic-bezier values, durations in ms) |
| Remotion | Playwright frame capture (same idea, fewer moving parts) | Remotion *may* run on ARM but was unreliable for Rishi; prefer plain HTML + Playwright |
| Tesseract video editor | FFmpeg + Playwright compositor | Recreate its layout as an HTML overlay; cut with FFmpeg |
| CapCut auto-captions | ElevenLabs Scribe words → **ASS subtitles** (libass) or HTML caption layer | Keep font, size, colours, highlight rules, max words per line |
| CapCut/Canva templates | HTML templates + exported PNG/SVG assets | Export every template element as files |
| Photoshop/Illustrator graphics | Exported **PNG (with alpha) / SVG** files in `assets/` | Export at final pixel size; keep source `.psd` optional |
| LUT applied in Resolve | `.cube` file + FFmpeg `lut3d` | Ship the `.cube` |
| Audio ducking in an NLE | FFmpeg `sidechaincompress` or volume automation from a JSON | Write the exact dB values |
| Loudness by ear | FFmpeg `loudnorm` two-pass to the target in §6 | |
| macOS `say` / any TTS | ElevenLabs TTS | Write voice name/ID and settings |
| Local Whisper / Descript transcript | ElevenLabs Scribe (word timestamps) | Same JSON shape as §5.2 |
| GPU AI image/video | Pre-render those assets now and ship them as files, **or** document the prompt + model so Rishi can decide | Never assume OpenBot can generate them locally |
| Mac fonts (SF Pro, Avenir from system) | Ship the font files in `assets/fonts/` | See §7.1 licensing note |
| Absolute paths `/Volumes/…`, `/Users/rishi/…`, `~/Desktop` | Paths **relative to repo root** | Use a `ROOT` variable resolved at runtime |

If a replacement changes the look, render a **side-by-side comparison** (original vs
replacement, same frame) into `docs/comparisons/` and note it in `HANDOFF.md → Deviations`.

---

## 3. Golden rules

1. **Self-contained.** Clone + `setup.sh` + `verify.sh` must work on a fresh ARM64
   Ubuntu box with only §1.1 tools. No file outside the repo, no Mac, no SSD.
2. **No secrets.** No API keys, tokens, `.env` with values, OAuth files, cookies,
   `settings.local.json`. Use `.env.example` with empty values. Run the secret scan (§11.3).
3. **Private repo only.** Verify `private: true` **before** the first push.
4. **Relative paths only.** Every script finds the repo root itself.
5. **Pinned versions.** `requirements.txt` with `==` pins (or `uv.lock`),
   `package.json` + `package-lock.json`, exact Playwright version.
6. **Deterministic.** Same input → same output. Seed any randomness; write seeds into the project file.
7. **Every stage is a command.** No "then open the app and…". Each stage runs from the CLI,
   reads files, writes files, and exits non-zero on failure.
8. **Never publish.** Nothing in the repo posts, schedules or messages anyone. Output stops at a
   review file. Rishi approves publishing separately.
9. **Keep Rishi's voice.** For talking-head edits, never replace his voice with TTS unless the
   style explicitly is TTS.
10. **Taste is code.** Every correction Rishi gave you becomes a written rule (§8). The rules
    file is as important as the scripts.
11. **Write for a stranger.** OpenBot has not seen your chat. If a decision isn't written in
    the repo, it doesn't exist.
12. **Don't rewrite on the way out.** Package the system that actually produced approved edits.
    Improvements go in a separate commit with a note.

---

## 4. Required repo layout

```
openbot-edit-<slug>/
├── HANDOFF.md                 ← START HERE. What this is, how to run it, status, deviations (template §14.1)
├── STYLE.md                   ← The style bible: look, pacing, rules, do/don't (template §14.2)
├── TWEAKS.md                  ← The Tweak Map: request → file → parameter (§9, template §14.3)
├── RULES.md                   ← Numbered taste rules learned from Rishi's feedback (§8)
├── FEEDBACK_LOG.md            ← Raw, dated feedback from Rishi, verbatim, with what changed
├── CHANGELOG.md               ← Versions of the system
├── manifest.json              ← Machine-readable index of stages, assets, specs (template §14.4)
├── setup.sh                   ← Installs everything into the repo (venv, node_modules, browser)
├── verify.sh                  ← Runs all checks + the fixture; exits 0 only if everything passes
├── run.sh                     ← One entry point: ./run.sh <stage|all> <project_dir>
├── .env.example               ← Names of env vars needed (empty values)
├── .gitignore / .gitattributes (LFS rules, §11.2)
├── requirements.txt (or pyproject.toml + uv.lock)
├── package.json + package-lock.json   (if Node/Playwright is used)
│
├── pipeline/                  ← The code. One script per stage (§5)
│   ├── 01_intake.*  02_transcribe.*  03_plan.*  04_cut.*  05_graphics.*
│   ├── 06_captions.*  07_sound.*  08_render.*  09_qc.*  10_review.*
│   └── lib/                   ← Shared helpers
│
├── templates/                 ← HTML/CSS/JS scenes, ASS caption styles, title cards, end cards
├── prompts/                   ← Any LLM prompts the pipeline uses (planning, hooks, b-roll picks)
│
├── assets/
│   ├── fonts/                 ← .ttf/.otf files + LICENSES.md
│   ├── brand/                 ← palette.json, palette.png swatch, logos (SVG + PNG), watermark
│   ├── images/                ← Backgrounds, textures, overlays, stickers, icons (PNG/SVG)
│   ├── video/                 ← Stock/B-roll loops, transitions, overlays (MP4/MOV with alpha if needed)
│   ├── sfx/                   ← Sound effects + sfx_index.json (§7.5)
│   ├── music/                 ← Beds + music_index.json (licence, BPM, mood, loudness)
│   ├── luts/                  ← .cube files
│   └── INVENTORY.md           ← Every asset: path, what it's for, source, licence, size
│
├── reference/                 ← Taste evidence: approved finals, reference frames, inspiration
│   ├── approved/              ← 2–5 approved final reels (or Drive links if huge) + their project files
│   ├── frames/                ← Key stills: hook frame, caption frame, graphic frame, end card
│   └── dont/                  ← Examples of rejected looks, each with a 1-line "why not"
│
├── examples/
│   └── fixture/               ← ONE small test project: inputs + expected outputs (§10.2)
│
└── docs/
    ├── architecture.md        ← Diagram of stages + data flow
    ├── comparisons/           ← Before/after when a tool was replaced (§2)
    └── troubleshooting.md     ← Known failures and fixes
```

You may add folders. You may not remove the bold-required files: `HANDOFF.md`, `STYLE.md`,
`TWEAKS.md`, `RULES.md`, `manifest.json`, `setup.sh`, `verify.sh`, `run.sh`,
`assets/INVENTORY.md`, `examples/fixture/`.

---

## 5. The pipeline contract

Not every style needs every stage. Mark unused stages `"enabled": false` in `manifest.json`.
Every stage MUST:

* be runnable alone: `./run.sh <stage> <project_dir>`
* read only from `<project_dir>` and the repo; write only to `<project_dir>/out/<stage>/`
* be **idempotent** (running twice gives the same result)
* log to `<project_dir>/logs/<stage>.log`
* exit non-zero with a clear message on failure

### 5.1 Project folder (one per reel)

```
projects/<ID>_<slug>_<YYYY-MM-DD>/
├── project.json        ← title, style version, format, seed, script text, options (template §14.5)
├── input/              ← raw clips (or a drive.json pointing to Drive files), voice notes, screenshots
├── script.txt          ← the intended script (if any)
├── out/<stage>/…       ← stage outputs
└── logs/
```

### 5.2 Stage list and file formats

| # | Stage | Input | Output | Notes |
|---|---|---|---|---|
| 01 | **intake** | `input/` | `out/01_intake/media.json` (ffprobe facts per clip), normalised copies (CFR, 48 kHz) | Fix VFR phone footage here (`-vsync cfr`) |
| 02 | **transcribe** | normalised audio | `out/02_transcribe/words.json` | ElevenLabs Scribe, word-level |
| 03 | **plan** | `words.json`, `script.txt`, `RULES.md` | `out/03_plan/edl.json` + `plan.md` (human-readable) | Takes/retakes chosen, silences removed, beats marked |
| 04 | **cut** | `edl.json` | `out/04_cut/cut.mp4` + `cut_words.json` (words re-timed to the cut) | FFmpeg only |
| 05 | **graphics** | `edl.json`, beats, templates | `out/05_graphics/*.mov|png` (alpha) or frame folders | Playwright scenes |
| 06 | **captions** | `cut_words.json`, caption style | `out/06_captions/captions.ass` (or HTML layer) | |
| 07 | **sound** | beats, `sfx_index.json`, music | `out/07_sound/mix.wav` + `placement.json` | SFX placement + ducking + loudness |
| 08 | **render** | everything above | `out/08_render/final.mp4` | Specs in §6 |
| 09 | **qc** | `final.mp4` | `out/09_qc/report.json` + contact-sheet PNG | Automatic checks (§10.3) |
| 10 | **review** | `final.mp4`, report | `out/10_review/` review copy + notes | **Never** posts |

**`words.json`** (MUST use this shape, whatever the source):

```json
{
  "source": "elevenlabs-scribe-v1",
  "language": "en",
  "duration_s": 42.18,
  "words": [
    {"w": "Maine", "start": 0.12, "end": 0.41, "clip": "take3.mov", "conf": 0.98},
    {"w": "AI",    "start": 0.43, "end": 0.70, "clip": "take3.mov", "conf": 0.99}
  ]
}
```

**`edl.json`** (the single source of truth for the cut):

```json
{
  "fps": 30,
  "canvas": [1080, 1920],
  "segments": [
    {"id": "s1", "src": "input/take3.mov", "in": 0.10, "out": 3.84,
     "crop": "punch-in-110", "beat": "hook", "note": "best hook delivery"},
    {"id": "s2", "src": "input/take5.mov", "in": 12.00, "out": 17.20, "crop": "wide"}
  ],
  "beats": [{"t": 0.0, "type": "hook"}, {"t": 3.74, "type": "point", "label": "1"}],
  "overlays": [{"template": "templates/stat-card.html", "start": 4.0, "end": 6.5,
                "params": {"value": "170", "label": "SFX in 33s"}}]
}
```

**`placement.json`** (sound):

```json
{"target_lufs": -14, "sfx": [{"file": "assets/sfx/whoosh_soft_02.wav", "t": 3.72, "gain_db": -9}],
 "music": {"file": "assets/music/bed_lofi_03.mp3", "gain_db": -24, "duck_db": -8}}
```

You may extend these files with extra keys. Do not rename the existing keys.

---

## 6. Output specs

Unless `STYLE.md` says otherwise:

| Item | Default |
|---|---|
| Canvas | **1080 × 1920**, 9:16 |
| Frame rate | **30 fps CFR** (match source if 25/24; state it) |
| Video codec | H.264 High, `yuv420p`, CRF 18 or ~12–18 Mb/s, `-movflags +faststart` |
| Audio | AAC 48 kHz stereo, 192–320 kb/s |
| Loudness | **−14 LUFS integrated**, true peak ≤ −1 dBTP (two-pass `loudnorm`) |
| Max length | Instagram Reels 90 s by default unless Rishi says otherwise |
| Safe zones (IG Reels) | Keep text/faces out of the **top 220 px** and **bottom 420 px**; keep 60 px side margins; right 140 px has IG buttons near the bottom |
| Captions | Burned in. Max 2 lines, ≤ 5 words per line unless the style says otherwise |
| Review copy | Same file, or 720p preview ≤ 50 MB for phone review |

Write the actual values your system uses into `manifest.json → specs`, even if they
equal the defaults.

---

## 7. Assets

**Rule: if the edit uses it, it is in the repo.** That includes things that seem
obvious (a default font, a whoosh you downloaded once, a background colour).

### 7.1 Fonts
* Put every font file used (`.ttf`/`.otf`, all weights used) in `assets/fonts/`.
* Add `assets/fonts/LICENSES.md`: font name, weight files, source, licence type.
  The repo is private and for Rishi's own use, but write down if a font is licensed
  (e.g. Avenir) so it's not shipped anywhere public.
* Templates must load fonts via `@font-face` with **relative** paths, or the
  pipeline must install them into a local fontconfig dir. **Never rely on a system font
  being present.** Add a font check to `verify.sh` (render a test string, confirm the
  correct family via Playwright `document.fonts.check()` or `fc-match`).

### 7.2 Colour palette → `assets/brand/palette.json`

```json
{
  "name": "Rishi v2",
  "colors": {
    "bg":        {"hex": "#0E0E10", "use": "main background"},
    "text":      {"hex": "#FFFFFF", "use": "body text, captions"},
    "accent":    {"hex": "#FFC83D", "use": "highlighted caption word, key numbers"},
    "accent2":   {"hex": "#3D8BFF", "use": "secondary highlight, arrows"},
    "danger":    {"hex": "#FF4D4D", "use": "'wrong way' callouts"},
    "card":      {"hex": "#1B1B1F", "use": "stat cards", "alpha": 0.92}
  },
  "gradients": [{"name": "hook-glow", "css": "radial-gradient(...)"}],
  "shadows":   [{"name": "card", "css": "0 12px 40px rgba(0,0,0,.45)"}],
  "rules": ["Only one accent colour per frame", "Never pure black #000"]
}
```

Also export `palette.png` (a swatch image) and use the same tokens as CSS variables in
`templates/_tokens.css`. **One source of truth:** templates read tokens. Never hard-code hex values in 12 places.

### 7.3 Images, logos, overlays
* SVG for logos/icons, PNG with alpha for everything else, exported **at final pixel size**.
* Name files by purpose: `logo_rishi_white.svg`, `arrow_curved_yellow.png`, `grain_overlay_1080x1920.png`.
* Screenshots used in edits: store in the project folder, not in `assets/`, unless reused.

### 7.4 Video assets
* B-roll, transitions, overlays: MP4 (H.264) or MOV ProRes 4444 if alpha is needed.
* Trim to what's used. Note the source and licence in `INVENTORY.md`.

### 7.5 Sound effects → `assets/sfx/` + `sfx_index.json`
* WAV 48 kHz (convert everything to 48 kHz once, at packaging time).
* Peak-normalise or note each file's loudness.
* Index every file. This is how OpenBot picks the right sound:

```json
[
  {"file": "whoosh_soft_02.wav", "category": "transition", "dur_s": 0.42,
   "peak_db": -1.0, "use": "between talking points", "default_gain_db": -9,
   "offset_s": -0.08, "notes": "starts 80 ms before the cut"},
  {"file": "pop_ui_01.wav", "category": "ui", "use": "each bullet appearing", "default_gain_db": -12}
]
```

* Write the **placement rules** in `RULES.md` (e.g. "never two SFX within 250 ms",
  "no SFX under the first 0.5 s of the hook", "whoosh lands 80 ms before the cut").

### 7.6 Music → `assets/music/` + `music_index.json`
File, BPM, mood, licence/source, default gain, where it's allowed (hook? whole reel?).

### 7.7 LUTs → `assets/luts/*.cube` with a note on which footage they're for.

### 7.8 Sizes and LFS
* Use **Git LFS** for `*.mp4 *.mov *.wav *.mp3 *.m4a *.png *.jpg *.jpeg *.webp *.psd *.otf *.ttf *.cube`.
* Single file > 1.5 GB: don't commit. Upload to Google Drive folder
  **`OpenBot Handoffs/<slug>/`** and list it in `INVENTORY.md` with the Drive link,
  size and SHA-256. Same for approved reels if they're huge.
* Keep the repo under ~5 GB total. Trim reference footage to the useful seconds.

### 7.9 `assets/INVENTORY.md` (required)
One table row per asset: path · purpose · used by (stage/template) · source · licence · size · SHA-256 (for LFS/Drive files).

---

## 8. Capturing taste

Code reproduces an edit. **Taste lets OpenBot make the *next* one right.** This
section is not optional.

1. **`FEEDBACK_LOG.md`**: every note Rishi gave during the build, **verbatim**, dated,
   with what you changed in response:
   ```
   ## 2026-12-14 · Reel R011 v3
   Rishi: "smooth karo, ye jerk ho raha hai"
   Change: punch-in easing linear → cubic-bezier(.22,1,.36,1), 280 ms → 420 ms (templates/punch.js L40)
   Rule: R-07
   ```
2. **`RULES.md`**: the general, reusable rules distilled from that log. Numbered, one line
   each, with the "why" and an example. Mark strength: **MUST** (Rishi rejected the
   opposite) / **PREFER** (Rishi liked it) / **TEST** (unconfirmed).
   ```
   R-07 MUST · Easing is never linear. Default cubic-bezier(.22,1,.36,1). Why: Rishi calls linear "jerky". (FEEDBACK 2026-12-14)
   R-12 MUST · "A little" bigger = +30 px, not +120 px. Why: vague size words were over-applied.
   ```
3. **`STYLE.md`**: the style bible (template §14.2): the feeling in one sentence, pacing
   (avg shot length, cuts per 10 s), hook formula, caption look, graphics language,
   sound language, colour, what makes it *Rishi's* and not a template.
4. **`reference/`**: approved finals, key frames, and a `dont/` folder of rejected looks
   with one line each on why.
5. **Numbers over adjectives.** Every subjective word ("snappy", "clean", "premium") must be
   translated into measurable values somewhere: ms, px, dB, frames, colours, words per line.
6. **Rishi's role.** Write down which steps Rishi does by hand (e.g. rough cut, picking
   options, phone audio check) and which the system does. OpenBot must not take over a
   step Rishi keeps for himself unless he says so.

---

## 9. The Tweak Map

Rishi will say things like *"captions thoda bada karo"*, *"less whooshes"*, *"hook pe zoom
mat karo"*. OpenBot must know **exactly where** to change it. `TWEAKS.md` maps plain requests
to files and parameters. Cover at least these:

| Request (plain words) | File | Parameter / place | Range / default | Rebuild from stage |
|---|---|---|---|---|
| Captions bigger/smaller | `templates/captions.ass` or `_tokens.css` | `--caption-size` | 64–96 px, default 78 | 06 |
| Caption position | same | `--caption-y` | 1180–1400 px | 06 |
| Caption highlight colour | `assets/brand/palette.json` | `accent` | — | 06 |
| Words per caption line | `manifest.json → specs.captions.max_words` | — | 3–6, default 4 | 06 |
| Faster/slower pacing | `pipeline/03_plan` config | `max_pause_ms`, `min_shot_s` | 120–350 ms | 03 |
| More/fewer zooms | `03_plan` config | `punch_in_every_s`, `punch_scale` | — | 03 |
| Zoom smoothness | `templates/punch.js` | `easing`, `duration_ms` | — | 05 |
| More/fewer SFX | `07_sound` config | `sfx_density`, `min_gap_ms` | — | 07 |
| SFX/music louder/quieter | `placement` defaults | `default_gain_db`, `music.gain_db` | — | 07 |
| Different hook style | `prompts/hook.md`, `templates/hook.html` | — | — | 03/05 |
| Colour grade | `assets/luts/` + render config | `lut`, `lut_strength` | 0–1 | 08 |
| End card / CTA | `templates/endcard.html` | text, duration | — | 05 |
| Output length cap | `manifest.json → specs.max_len_s` | — | — | 03 |

Add every knob your system actually has. If a knob doesn't exist yet but Rishi asked for that
kind of change during the build, **add the knob** before handing off.

---

## 10. Verification

### 10.1 `setup.sh`
* Creates `.venv` (via `uv venv` or `python3 -m venv`) and installs pinned requirements.
* Runs `npm ci` and installs the pinned Playwright Chromium **into the repo**
  (`PLAYWRIGHT_BROWSERS_PATH="$ROOT/.browsers"`).
* Installs fonts into a repo-local fontconfig dir if needed.
* Checks `ffmpeg`, `ffprobe`, `convert`, `tesseract`, `git lfs` exist; prints versions.
* Never uses `sudo`. Never writes outside the repo (except package caches).

### 10.2 The fixture (`examples/fixture/`)
* A **small** real project (5–15 s of footage, or the first beats of an approved reel)
  with all inputs, **including a saved `words.json`** so verification doesn't need a paid
  API call.
* Expected outputs: `expected/edl.json`, `expected/final.mp4` (or key frames
  `expected/frames/t=02.0.png` …), `expected/qc_report.json`.
* `verify.sh` runs the pipeline from stage 03 on the fixture and compares:
  * duration within ±1 frame
  * frame count, resolution, fps, codecs exact
  * key frames similar (SSIM ≥ 0.97, via `ffmpeg -lavfi ssim`)
  * loudness within ±0.5 LU
  * OCR of caption frames contains the expected words

### 10.3 Automatic QC (stage 09), at minimum
* specs match §6 / `manifest.json`
* no black or frozen frames > 0.5 s (`blackdetect`, `freezedetect`)
* audio: no clipping, loudness on target, no silence > 1.2 s (`silencedetect`)
* captions inside safe zones (check rendered boxes or OCR bounding boxes)
* duration ≤ cap
* writes a contact sheet (one frame per second) for a quick human look

### 10.4 Prove it on Linux ARM before pushing
Best: run `setup.sh && verify.sh` in an ARM64 Ubuntu 24.04 container
(`docker run --platform linux/arm64 ubuntu:24.04`, or a Linux VM; Apple Silicon Macs run ARM64 Linux natively).
If you can't, at least:
`grep -rnE "/Volumes/|/Users/|osascript|afconvert|VideoToolbox|h264_videotoolbox|nvenc|cuda|\bsay\b|open -a" .`
must return nothing, and you must say in `HANDOFF.md → Status` that Linux verification is pending.

---

## 11. Pushing to GitHub

### 11.1 Create the repo
* Owner: **`singhrishipratap62-dot`**. Name: **`openbot-edit-<slug>`** (lowercase, hyphens).
* **Private.** Check it before pushing:
  `gh repo view singhrishipratap62-dot/openbot-edit-<slug> --json isPrivate` → must be `true`.
* Never push to a public repo (`Teachin-Claude`, `rishi-reels-studio` are **public**).

### 11.2 LFS and ignore rules
```
git lfs install
git lfs track "*.mp4" "*.mov" "*.wav" "*.mp3" "*.m4a" "*.png" "*.jpg" "*.jpeg" "*.webp" "*.psd" "*.otf" "*.ttf" "*.cube"
```
`.gitignore` at least: `.venv/ node_modules/ .browsers/ projects/*/out/ projects/*/logs/ *.log .env .DS_Store __pycache__/ .claude/settings.local.json`

### 11.3 Secret scan (must be clean)
```
grep -rIlE "sk_[A-Za-z0-9]{20,}|xi-api-key|api[_-]?key\s*[:=]\s*['\"][^'\"]{8,}|BEGIN .*PRIVATE KEY|ya29\.|refresh_token|client_secret" . --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=.venv
```
Anything real → remove it, rotate it if it was ever committed, use `.env.example`.

### 11.4 Commit and push
* Meaningful commits (at least: code, assets, taste docs, fixture).
* Tag the handoff: `git tag v1.0-handoff && git push --tags`.
* Generate `MANIFEST.sha256` of all files except `.git` and commit it.

### 11.5 Register it in the hub
In `singhrishipratap62-dot/openbot-edit-handoffs`, append one row to `REGISTRY.md`:

| Slug | Repo | What it makes | Version/tag | Linux-verified? | Date | Built with |
|---|---|---|---|---|---|---|

### 11.6 Tell Rishi (one short message)
"Handoff pushed: `<repo>` tag `<tag>`. Linux-verified: yes/no. Deviations: N. Give OpenBot this
line: *Take over `<repo>`: read HANDOFF.md and follow the OpenBot Edit Handoff Guide §12.*"

Don't message anyone else. Don't post anything.

---

## 12. Receiving side

This is what OpenBot Main does after the push. **Builders:** read it so your package fits.

1. Clone the repo into `/var/lib/openbot/OpenBot/Shared/edit-systems/<slug>/` and `git lfs pull`.
2. Read `HANDOFF.md`, `STYLE.md`, `RULES.md`, `TWEAKS.md`, `manifest.json`, in that order.
3. `./setup.sh`, then `./verify.sh`. Report to Rishi **which stages passed**, in plain words.
4. **Adaptation protocol.** If anything needs a tool OpenBot doesn't have (§1.3):
   1. Look it up in §2 and in `HANDOFF.md → Deviations`.
   2. Build the replacement with §1.1 tools on a **branch** (`openbot/adapt-<thing>`).
   3. Render a side-by-side against `reference/` or the fixture's expected frames.
   4. If the SSIM/visual match is good, merge it and note it in `CHANGELOG.md`. If not,
      show Rishi the comparison and ask, with a recommendation.
   5. Never change the look silently.
5. Run one real reel on Rishi's clips → private review copy on Drive → Rishi approves or
   gives feedback.
6. Feedback loop: every note → `FEEDBACK_LOG.md` (verbatim) → rule in `RULES.md` → change via
   `TWEAKS.md` → commit with a message that cites the rule. Push to the same repo.
7. OpenBot never publishes edits without Rishi's approval.

---

## 13. Final checklist

Copy this into `HANDOFF.md → Status` and tick it honestly.

- [ ] Repo is **private** (checked before first push)
- [ ] `HANDOFF.md`, `STYLE.md`, `RULES.md`, `TWEAKS.md`, `FEEDBACK_LOG.md`, `manifest.json` filled
- [ ] No tool from §1.3 left in the pipeline, or each one listed under Deviations with a plan
- [ ] No absolute paths, no Mac-only commands (grep in §10.4 is clean)
- [ ] All fonts in `assets/fonts/` with `LICENSES.md`; templates load them relatively
- [ ] `palette.json` + `_tokens.css` match; no stray hard-coded colours
- [ ] Every SFX/music file indexed with use + default gain; SFX rules in `RULES.md`
- [ ] `assets/INVENTORY.md` lists every asset; Drive-hosted files have links + SHA-256
- [ ] Every stage runs alone from CLI; `run.sh all` works
- [ ] Fixture includes `words.json` (no paid call needed) and expected outputs
- [ ] `setup.sh && verify.sh` pass on ARM64 Linux (or "pending" stated clearly)
- [ ] Secret scan clean; `.env.example` only
- [ ] LFS tracking on; no file > 1.5 GB in git
- [ ] `MANIFEST.sha256` committed; handoff tag pushed
- [ ] Row added to hub `REGISTRY.md`
- [ ] Rishi got the one-line takeover message

---

## 14. Templates

### 14.1 `HANDOFF.md`

```markdown
# <Style name> · OpenBot handoff

## What this makes
One sentence. E.g. "Hinglish talking-head reels for @rishi.docx with a synced stat-card layer, 30–60 s."

## Start here (for OpenBot)
1. git lfs pull
2. ./setup.sh
3. ./verify.sh
4. ./run.sh all projects/<ID>_<slug>_<date>

## Status
(checklist from §13, ticked honestly)
Linux-verified: yes / pending (why)
Last approved reel built with this exact version: <name, date, link>

## Inputs Rishi provides
Raw takes (where from), script?, screenshots?, notes?

## What Rishi does by hand vs what the system does
| Step | Who |

## Stages enabled
01 intake ✓ · 02 transcribe ✓ · … (match manifest.json)

## Paid/external calls
| Stage | Service | Model/params | Approx cost per reel |

## Deviations
| Original tool/step | Replacement | Visual impact | Comparison file |

## Known issues
## Contacts / history
Built with: <agent + app>, <dates>. Previous versions: …
```

### 14.2 `STYLE.md`

```markdown
# <Style name> · style bible

**The feeling in one line:**
**Who it's for:**
**What makes it Rishi's (not a template):**

## Format
Canvas, fps, length range, language (Hinglish/English/Hindi), voice (Rishi / TTS)

## Structure
Hook (0–3 s): formula + example
Body: beat pattern
Close/CTA: what, how long

## Pacing
Avg shot length (s), max pause (ms), cuts per 10 s, punch-in rules

## Captions
Font, weight, size px, colours, highlight rule, words/line, position, animation (ms, easing)

## Graphics language
Card styles, arrows, numbers, icons, entrance/exit animations (ms, easing), max on screen

## Sound language
SFX categories + when; music mood + level; ducking; loudness

## Colour
Palette tokens, grade/LUT, rules

## Do / Don't
✓ … ✗ … (link reference/ and reference/dont/ files)
```

### 14.3 `TWEAKS.md`
Use the table in §9; one row per knob.

### 14.4 `manifest.json`

```json
{
  "name": "openbot-edit-rishi-talking-head",
  "version": "1.0.0",
  "guide_version": "1.0",
  "built_with": "Claude Code on Mac, Dec 2026",
  "entry": "./run.sh",
  "stages": [
    {"id": "01_intake", "enabled": true, "cmd": "pipeline/01_intake.py", "in": ["input/"], "out": ["out/01_intake/media.json"]},
    {"id": "02_transcribe", "enabled": true, "cmd": "pipeline/02_transcribe.py", "external": "elevenlabs-scribe"}
  ],
  "specs": {
    "canvas": [1080, 1920], "fps": 30, "vcodec": "libx264", "pix_fmt": "yuv420p",
    "crf": 18, "acodec": "aac", "ar": 48000, "lufs": -14, "true_peak": -1,
    "max_len_s": 90, "safe": {"top": 220, "bottom": 420, "side": 60},
    "captions": {"font": "assets/fonts/Inter-Bold.ttf", "size": 78, "max_words": 4, "max_lines": 2}
  },
  "assets": {
    "fonts": "assets/fonts/", "palette": "assets/brand/palette.json",
    "sfx_index": "assets/sfx/sfx_index.json", "music_index": "assets/music/music_index.json"
  },
  "requires": {"ffmpeg": ">=7.0", "node": ">=22", "python": ">=3.12", "playwright": "<exact>", "imagemagick": "6.9", "tesseract": ">=5"},
  "env": ["ELEVENLABS_API_KEY (provided by OpenBot)"],
  "fixture": "examples/fixture/"
}
```

### 14.5 `project.json`

```json
{
  "id": "R012", "slug": "agents-begging-you", "date": "2026-12-28",
  "style_version": "1.0.0", "language": "hinglish", "seed": 42,
  "format": {"canvas": [1080, 1920], "fps": 30, "max_len_s": 60},
  "script_file": "script.txt",
  "options": {"captions": true, "music": "bed_lofi_03", "cta": "Comment EDIT"},
  "notes": "Rishi wants the hook without zoom this time"
}
```

### 14.6 `verify.sh` skeleton

```bash
#!/usr/bin/env bash
set -euo pipefail
ROOT="$(cd "$(dirname "$0")" && pwd)"; cd "$ROOT"
fail(){ echo "FAIL: $*" >&2; exit 1; }
for t in ffmpeg ffprobe convert tesseract; do command -v $t >/dev/null || fail "$t missing"; done
sha256sum -c MANIFEST.sha256 --quiet || fail "checksum mismatch"
grep -rnE "/Volumes/|/Users/|osascript|videotoolbox|nvenc" pipeline templates && fail "non-portable reference" || true
F=examples/fixture; rm -rf "$F/out"
./run.sh all "$F" --from 03
.venv/bin/python pipeline/lib/compare.py "$F/out/08_render/final.mp4" "$F/expected" || fail "fixture mismatch"
echo "ALL CHECKS PASSED"
```

### 14.7 `.gitattributes`

```
*.mp4 filter=lfs diff=lfs merge=lfs -text
*.mov filter=lfs diff=lfs merge=lfs -text
*.wav filter=lfs diff=lfs merge=lfs -text
*.mp3 filter=lfs diff=lfs merge=lfs -text
*.m4a filter=lfs diff=lfs merge=lfs -text
*.png filter=lfs diff=lfs merge=lfs -text
*.jpg filter=lfs diff=lfs merge=lfs -text
*.jpeg filter=lfs diff=lfs merge=lfs -text
*.webp filter=lfs diff=lfs merge=lfs -text
*.psd filter=lfs diff=lfs merge=lfs -text
*.otf filter=lfs diff=lfs merge=lfs -text
*.ttf filter=lfs diff=lfs merge=lfs -text
*.cube filter=lfs diff=lfs merge=lfs -text
```

---

### A working example already exists
`singhrishipratap62-dot/gradnext-auto-consulting-reel` (private) is a handoff that already
runs on OpenBot's server: Playwright/FFmpeg engine, Python stage wrappers, pinned runtime,
licensed fonts, a browser fixture and an asset inventory. When in doubt, copy its shape.

*End of guide.*
