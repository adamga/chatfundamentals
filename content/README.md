# Chronicle Fundamentals Workshop — Explainer Videos & Media Kit

This folder contains the narrated explainers, companion guides, captions, transcripts, and live app screenshots for the **60-Minute Chronicle Fundamentals Hands-On Lab**. Participants do not need the media authoring tools.

---

## 📦 Deliverables at a Glance

### 1. 1080p Motion-Graphics Explainer Videos (Narrated by Foundry `gpt-audio-1.5`)
- **[`Participant-Explainer.mp4`](./Participant-Explainer.mp4)** *(1920×1080 · 30fps · H.264 + 192 kbps AAC + embedded English subtitles · `3m 15.8s` · Foundry `gpt-audio-1.5` voice: `coral`)*
  - Kid-friendly, energetic participant intro covering lab goals, the Zero-Package LEGO Rule, a quick walkthrough of all 5 steps (`Lab 00` → `Lab 04`), and live motion footage of the finished app running at `http://127.0.0.1:3210/`.
  - Paired captions & transcript: [`Participant-Explainer.srt`](./Participant-Explainer.srt) · [`Participant-Explainer.vtt`](./Participant-Explainer.vtt) · [`transcripts/Participant-Explainer-Transcript.md`](./transcripts/Participant-Explainer-Transcript.md)
- **[`Instructor-Explainer.mp4`](./Instructor-Explainer.mp4)** *(1920×1080 · 30fps · H.264 + 192 kbps AAC + embedded English subtitles · `4m 33.4s` · Foundry `gpt-audio-1.5` voice: `alloy`)*
  - Facilitator briefing covering the workshop scenario, 10-minute pre-flight setup, 60-minute pacing rhythm, coaching during AI generation turns, battle-tested 30-second troubleshooting rescues, emergency catch-up valves, and debrief cues.
  - Paired captions & transcript: [`Instructor-Explainer.srt`](./Instructor-Explainer.srt) · [`Instructor-Explainer.vtt`](./Instructor-Explainer.vtt) · [`transcripts/Instructor-Explainer-Transcript.md`](./transcripts/Instructor-Explainer-Transcript.md)

### 2. Printable / Markdown Companion Guides & Live App Media
- **[`Participant-Quickstart-Guide.md`](./Participant-Quickstart-Guide.md)** — One-page learner cheat sheet & finish-line Treasure Hunt.
- **[`Instructor-Delivery-Guide.md`](./Instructor-Delivery-Guide.md)** — Complete facilitator run-of-show, coaching cues, and troubleshooting table.
- **[`assets/screenshots/`](./assets/screenshots/)** — 8 crisp `1920×1080` PNG screenshots captured from the completed Fundamentals lab app running locally at `http://127.0.0.1:3210/`.
- **[`assets/clips/live-app-tour.webm`](./assets/clips/live-app-tour.webm)** — Live Playwright screen-recording tour of `http://127.0.0.1:3210/` (Open dialogs, Date/Name sorting, Dark/White mode toggle, full conversation story, before/after Myers diff, and Global Search).

---

## 🔁 Rebuilding Any Asset From Source

These optional maintainer scripts live in [`scripts/`](./scripts/). Recapturing the browser tour uses the reference app's Playwright tooling; rebuilding the videos from checked-in screenshots does not require that step or npm.

```powershell
# 1. Re-capture live 1920x1080 screenshots & browser tour from http://127.0.0.1:3210/
node .\content\scripts\capture_app_media.mjs

# 2. Synthesize / update narration audio via Microsoft Foundry gpt-audio-1.5
#    (Requires environment variables only when narration text changes or --force is passed; cached WAVs reuse offline.
#     Use --windows-voice only as an offline fallback when Foundry credentials are unavailable.)
$env:FOUNDRY_AUDIO_ENDPOINT = "https://<your-foundry-resource>.services.ai.azure.com/openai/v1/chat/completions"
$env:FOUNDRY_AUDIO_MODEL    = "gpt-audio-1.5"
$env:AZURE_TENANT_ID        = "<your-tenant-id>"
$env:AZURE_CLIENT_ID        = "<your-app-client-id>"
$env:AZURE_CLIENT_SECRET    = "<your-client-secret>"
python .\content\scripts\generate_tts.py participant instructor

# 3. Render 1080p30 motion-graphics MP4 videos with AAC audio & embedded English subtitles
python .\content\scripts\build_videos.py participant instructor
```
