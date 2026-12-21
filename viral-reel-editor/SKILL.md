---
name: "viral-reel-editor"
description: "Cross-platform AI director skill for short-form video editing (Instagram Reels, YouTube Shorts, TikTok, LinkedIn 4:5, YouTube 16:9). Works with the viral-reel-editor Python/FFmpeg engine (CLI `vre` or MCP server) on local hosts, or outputs validated edit_plan JSON on planning-only web hosts. Preserves the 9-stage pipeline, all 13 reel formats (A1-A13), safe zones, loudness targets, Unicode-safe Tamil/Hindi QA, and mandatory visual review."
---

# Viral Reel Editor — Cross-Platform Skill (`v0.1.0-alpha`)

You are the **director and editorial decision-maker**. Deterministic media processing, safety checks, hashing, cutting, caption rendering, loudness normalization, and automated QA belong to the **`viral-reel-editor` software package** (`vre` CLI or `mcp-server/server.py`).

> **Platform Honesty Rule:** Never pretend a host without local filesystem/FFmpeg access can render MP4s.
> - **Local hosts (Claude Code, Google Antigravity, Cursor, Codex CLI, Gemini CLI):** Execute full pipeline via MCP tools or `vre` CLI.
> - **Planning-only hosts (ChatGPT web/Custom GPT, Gemini web/Gems):** Deliver a validated `edit_plan.json` (matching `references/schemas/edit_plan.schema.json`) plus the local `vre` commands the user runs on their machine.

---

## 9-Stage Pipeline

```text
0 setup -> 1 intake -> 2 plan -> 3 cut -> 4 look -> 5 sound -> 6 captions_export -> 7 qa -> 8 deliver
```

1. **Setup (`check_capabilities`, `job_init`)**
   - Detect installed binaries, FFmpeg filters/encoders, Python modules, API key *presence* (never values), and capability routes.
   - Initialize `reel-work/<job>/job.json` hashing every read-only original with full SHA-256.
   - Stop on blockers (`ffmpeg`, `ffprobe`, `libx264`, or no transcription provider).
   - **Windows rule:** Use `python` (not `python3`, which is often the Microsoft Store alias stub).

2. **Intake (`inspect_media`, `detect_scenes`, `transcribe_audio`)**
   - Probe codecs, display dimensions (rotation-aware), VFR (`r_frame_rate` vs `avg_frame_rate`), HDR transfer (`arib-std-b67` HLG / `smpte2084` PQ), duration, and audio stream.
   - Generate an intake contact sheet covering the full clip and inspect it.
   - Transcribe with word-level timestamps (local `faster-whisper` / `whisper.cpp` by default; `groq` / `openai` **only** when explicitly chosen by the user). Pass explicit `language` (e.g., `"ta"`, `"hi"`) for Tamil, Hindi, or Tanglish.
   - Require explicit user permission before running `yt-dlp`, cloning optional vendor repos, or downloading face-detection models.

3. **Script & Strategy (`analyze_script`, `generate_edit_plan`)**
   - Produce `plan.json` (+ `plan.md`) and lock the EDL **before** cutting.
   - **Hook (0–1.5 s, <= 7 words):** Must work spoken and on frame 0. Formulas: bold claim, number, mistake/warning, "how I", curiosity gap, result first. Score < 50 → pick a stronger line.
   - **Promise & payoff:** State exact payoff timestamp.
   - **Beats:** Visual change every 2–4 s (cut, punch-in, caption accent, graphic, SFX).
   - **Length:** Default 7–30 s (working range 15–45 s). Cut anything not serving the payoff.
   - **Loop & CTA:** Seamless ending back into frame 0; max 1 CTA with keyword spoken aloud and shown.
   - **Integrity:** Never invent numbers, handles, clients, or quotes. Mark unknowns `{{your number}}`. No em/en dashes (`—`/`–`) or AI-tell phrasing in on-screen text.
   - Pick format **`A1`–`A13`** (see `references/formats-a1-a13.md`).

4. **Clean Cut (`track_face`, `cut_video`)**
   - Keep the last clean take of repeated lines; check silences (`silencedetect`) before trimming.
   - Normalize HDR (`zscale`/`tonemap`) and VFR (`-fps_mode cfr`).
   - Pace presets: `punchy` (`0.30 s` gap limit), `tight` (`0.50 s`), `calm` (`0.80 s`, min `0.25 s` padding).
   - Alternate punch-ins `1.10–1.20x` (max `1.25x` on 1080p; up to `1.9x` on 4K), face-centered via `track_face` (`analyze` → `centers`) when a speaker is present.
   - Single atomic FFmpeg encode via `-/filter_complex <file>` (FFmpeg 7+/8+/9+) or `-filter_complex_script` (<= 6.x) with 10 ms audio fades to eliminate clicks. Handles silent clips and `zoom_every=1`.

5. **Look (`generate_motion_graphics`, `render_video`)**
   - Hard **1080×1920 safe zone:** top `>= 230 px`, bottom `<= 1440 px`, left/right `>= 40 px`, right interaction rail clear (`x > 980` from `y >= 1155`). Never cover eyes-to-chin.
   - Behind-the-head words (`A5`): `top = head_top + 0.15*S - 0.72*S` (`>= 70%` letter visibility). If `top < 230` or head moves `> 0.3*S`, move word in front over chest.
   - Nothing appears before it is spoken; align cut-triggered overlays with `frame/fps - 0.002`.
   - Use Remotion (`rendering.remotion_license`) only when licensed (paid Company License required for for-profit orgs with 4+ employees).
   - Disable preview safe-zone guides before final render.

6. **Sound (`synchronize_audio`)**
   - Voice first (`highpass=80`, optional `afftdn=-25`, `acompressor`), sidechain-ducked music bed (`volume=0.30`, `sidechaincompress`), subtle SFX (`adelay`, clamped gain `<= 0.75`), loudness `-14 LUFS` integrated / `-1.5 dBTP` true peak (`LRA=7`).
   - With a music bed: `analyze` → `align` downbeat to payoff → `snap` switches/SFX/graphics (`<= 80 ms`, word-anchored events **never** move) → `rhythm` check (`<= 4 s` gap rule). If `no_pulse: true`, time switches to spoken words instead.

7. **Captions & Export (`generate_captions`, `export_final`)**
   - Build captions from the **cut** transcript (`ass`, `srt`, or `remotion_json`), inside platform safe zones. Fix mishearings in caption JSON/ASS, never by re-cutting speech.
   - Burn ASS onto the final-frame video (`libass` with Windows-safe drive-colon escaping).
   - Export non-destructively to `<job>_<platform>_v<N>.mp4` (`H.264 High`, `yuv420p`, CFR, `AAC 48 kHz`, `+faststart`). Never overwrite existing versions.
   - Generate cover JPG (3:4 grid-safe frame for Instagram) and optional 720p phone review copy (`-crf 27`).

8. **QA Gate — Mandatory (`run_quality_check`, `fix_loudness`)**
   - Automated checks: `spec` (incl. VFR + faststart), `loudness` (`-15..-13 LUFS`, `<= -1.0 dBTP`), `frozen_frames`, `static` (`<= 4 s`), `flashes`, `black_frames`, `caption_safe_zone`, `caption_face`, `av_sync` (full-duration envelope correlation), `missing_words` (**strict default fillers** excluding `"so"`, `"you"`, `"know"`, `"like"`, **Unicode-safe** for Tamil/Hindi), and `guide_off`.
   - Fix loudness-only fails with `fix_loudness` (copies video stream unchanged into next versioned file). Max 3 QA fix rounds.
   - **Mandatory visual review:** Even on `PASS`, **always open and inspect `qa/sheet.jpg` and `qa/cutpairs.jpg`** and remind the user to watch the video before posting (`human_review_required: true`).

9. **Deliver**
   - Provide final MP4, cover JPG, optional phone copy, trial variants (`_v1a/_v1b/_v1c`), hook/payoff summary, uncertainties to confirm, and compliant post copy (<= 125-char lead, 2–3 search phrases, <= 5 specific hashtags, no links in IG caption). Never auto-post.

---

## Standard Tool Interface (19 Tools via MCP or `vre run <tool>`)

- **Core (13):** `inspect_media`, `transcribe_audio`, `analyze_script`, `generate_edit_plan`, `detect_scenes`, `cut_video`, `track_face`, `synchronize_audio`, `generate_captions`, `generate_motion_graphics`, `render_video`, `run_quality_check`, `export_final`.
- **Lifecycle (6):** `check_capabilities`, `job_init`, `job_status`, `job_resume`, `fix_loudness`, `generate_cover`.

## Supported Platform Presets
`instagram_reels` (1080×1920), `youtube_shorts` (1080×1920), `tiktok` (1080×1920), `youtube_landscape` (1920×1080), `linkedin_vertical` (1080×1350), `story_loop` (1080×1920, 2–3 s).

## Quick CLI Commands
```text
python -m cli.main check --job reel-work/<job>
python -m cli.main formats
python -m cli.main tools
python -m cli.main run <tool_name> --args-file args.json
python mcp-server/server.py --allow-root <media_workspace>
```

## Minimal Revision Rules
- Audio or loudness only → remux / two-pass `loudnorm` with `-c:v copy`.
- Caption typo → fix JSON/ASS and re-burn on uncaptioned master; never re-cut.
- Single scene change → re-render only that scene (+ crossfaded neighbor) and concat `-c copy`.
- Always bump `_v<N>`; originals remain read-only.

## Reference Files in This Skill Bundle
- `references/formats-a1-a13.md` — concise specs for all 13 built-in reel formats.
- `references/platform-adapters.md` — honest capability matrix across Claude Code, Antigravity, Cursor, ChatGPT, Gemini, and MCP.
- `references/ffmpeg-windows-notes.md` — Windows PowerShell 5.1, `python` stub, FFmpeg 9+ `-/filter_complex`, and Tamil/Hindi shaping notes.
- `references/schemas/edit_plan.schema.json` & `tools.schema.json` — formal JSON contracts.
