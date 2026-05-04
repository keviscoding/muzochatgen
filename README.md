# Muzo Chat Generator

Viral Instagram-DM-style script + visual generator for Muzo's
freelance editor network. Editors use the web tool to produce 10-20
TikTok / Reels / Shorts videos per day without making creative
decisions per video — they pick a tonal mode, click Generate, and
download a CapCut-ready PNG frame pack.

## What it does

Given a hook image (or none), tonal mode, length, and twist
preference, it produces:

1. **A JSON script** — 10–28 message Instagram DM conversation,
   paced for short-form video, with a marked "Muzo reveal" moment.
2. **Rendered PNG frames** — pixel-perfect Instagram DM overlay at
   1080x1920, one frame per bubble-reveal.
3. **A `manifest.json`** — per-frame durations editors import into
   CapCut for timelapse timing.

## Tonal modes

| Mode | Tone | Example opener |
|---|---|---|
| `playful_goofball` | Silly / creative metaphors | "okay ocean's 11, what casino are we robbing" |
| `cocky_critic` | Arrogant rating / review | "Face card: ⭐⭐⭐⭐⭐ / Customer service: ⭐" |
| `forward_direct` | Bold sexual energy msg 1 | "Respectfully, I want to ruin your life a little" |
| `smooth_recovery` | Ex / rejection / loyalty-test | "My phone must be broken, no apology notification" |
| `dark_taboo` | Taboo setup (HIGH reach, HIGH ban) | "You look a lil too comfortable in my hoodie 👀" |

Recommended traffic mix: 70% playful, 20% forward, 5% cocky, 5%
smooth. Avoid `dark_taboo` until distribution platforms prove they
tolerate it.

## Local CLI usage

One-time setup:

```bash
pip install -r marketing/requirements.txt
python -m playwright install chromium
export GEMINI_API_KEYS="key1,key2,key3"   # AI Studio keys
```

Run:

```bash
# One-shot: generate + render + open Finder
python -m marketing.pipeline \
  --mode playful_goofball \
  --opener-bias balanced \
  --length short \
  --random-hook \
  --out ~/Desktop/muzo_demo \
  --open
```

## Web UI (for editors)

```bash
# Run locally (no auth if MUZO_EDITOR_TOKEN unset)
uvicorn marketing.web:app --host 0.0.0.0 --port 8080
```

Open http://localhost:8080 in a browser.

With auth enabled (`MUZO_EDITOR_TOKEN=xxxxxxxx`), editors open:

```
https://<deployed-url>/?token=xxxxxxxx
```

## Deploying to DigitalOcean App Platform

1. Generate an editor token:
   ```bash
   openssl rand -base64 24
   ```
2. Open `.do/editor-app.yaml` and replace:
   - `MUZO_EDITOR_TOKEN` → the token from step 1
   - `GEMINI_API_KEYS` → your comma-separated AI Studio keys
3. Create the app:
   ```bash
   doctl apps create --spec .do/editor-app.yaml
   ```
   Or use the DO dashboard → Apps → Create → Import App Spec.
4. First deploy takes ~8-10 min (Chromium image is large).
5. Get the app URL from the DO dashboard and share with editors:
   ```
   https://muzo-editor-XXXX.ondigitalocean.app/?token=YOUR_TOKEN
   ```

## Cost

| Unit | Cost |
|---|---|
| One script | ~$0.04 (Gemini 3.1 Pro) |
| One render | ~$0 (local compute) |
| DO app (basic-xs) | $12 / month |
| 1000 videos / day | ~$40 / day |

## Repo layout

```
marketing/
  client.py           — Gemini client + key rotation
  corpus.py           — Loads training transcripts
  prompts.py          — System prompt + tonal modes + schema
  generate.py         — Script generator CLI + core
  render.py           — Playwright renderer CLI + core
  pipeline.py         — One-shot: generate + render
  web.py              — FastAPI editor-facing web UI
  templates/
    dm.html           — Instagram DM HTML template (purple gradient)
  Dockerfile          — Deployment container
  requirements.txt    — Python deps
MARKETING TRAINING CHATS/
  training data 1.txt — 16 hand-written viral transcripts
  training data 2.txt — 12 hand-written viral transcripts
hook_images_v2/        — 89 curated hook images
.do/
  editor-app.yaml     — DO App Platform spec
```
