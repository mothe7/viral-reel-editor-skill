# Viral Reel Editor — Cross-Platform AI Director Skill (`v0.1.0-alpha`)

[![Release](https://img.shields.io/github/v/release/mothe7/viral-reel-editor-skill?include_prereleases)](https://github.com/mothe7/viral-reel-editor-skill/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agents](https://img.shields.io/badge/AI%20Agents-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20Cursor%20%7C%20Gemini-brightgreen)](viral-reel-editor/references/platform-adapters.md)

**Viral Reel Editor** is a cross-platform AI director skill for short-form video editing (**Instagram Reels**, **YouTube Shorts**, **TikTok**, **LinkedIn 4:5**, and **YouTube 16:9**). It guides AI coding agents and planning assistants through a structured 9-stage pipeline, 13 reel formats (`A1`–`A13`), platform safe zones, loudness targets (`-14 LUFS`), Unicode-safe Tamil/Hindi caption QA, and mandatory visual review.

> **Scope Notice:** This repository contains the standalone **skill package** (`viral-reel-editor/SKILL.md`, references, and JSON schemas). Deterministic video/audio processing (`ffmpeg`, `ffprobe`, `faster-whisper`) is handled separately by the **`viral-reel-editor` Python/FFmpeg engine** (`vre` CLI or `mcp-server/server.py`). On planning-only web hosts (ChatGPT / Gemini web), the skill outputs validated `edit_plan.json` files for local execution.

---

## Quick Start

```bash
git clone https://github.com/mothe7/viral-reel-editor-skill.git
```

Copy `viral-reel-editor/` into your agent's skill directory:
- **Google Antigravity / OpenAI Codex / Cursor:** `.agents/skills/viral-reel-editor/`
- **Claude Code:** `.claude/skills/viral-reel-editor/`

See [`viral-reel-editor/references/platform-adapters.md`](viral-reel-editor/references/platform-adapters.md) for the full host capability matrix.

---

## 9-Stage Editing Pipeline

```text
0 setup -> 1 intake -> 2 plan -> 3 cut -> 4 look -> 5 sound -> 6 captions_export -> 7 qa -> 8 deliver
```

1. **Setup** — Check installed binaries (`ffmpeg`, `ffprobe`, `libx264`), transcription providers, and initialize SHA-256 job tracking.
2. **Intake** — Probe codecs, rotation, VFR, HDR, generate contact sheets, and transcribe with word-level timestamps.
3. **Plan** — Lock `plan.json` / EDL before cutting, select format (`A1`–`A13`), hook (`0–1.5 s`, `<= 7` words), and loop/CTA.
4. **Cut** — Normalize HDR/VFR, apply pace presets (`punchy`, `tight`, `calm`), and face-centered punch-ins.
5. **Look** — Enforce 1080×1920 safe zones, behind-the-head text placement (`A5`), and frame-accurate overlays.
6. **Sound** — Voice-first processing, sidechain-ducked music bed, and `-14 LUFS` / `-1.5 dBTP` loudness targeting.
7. **Captions & Export** — Burn cut-aligned ASS captions, export non-destructive versioned MP4s (`+faststart`), and generate cover JPGs.
8. **QA Gate** — Automated spec, loudness, A/V sync, safe-zone, and Unicode-safe `missing_words` checks plus mandatory visual contact-sheet review.
9. **Deliver** — Output final assets, trial variants, and compliant post copy without auto-posting.

---

## Repository Contents

```text
viral-reel-editor/
├── SKILL.md
└── references/
    ├── ffmpeg-windows-notes.md
    ├── formats-a1-a13.md
    ├── platform-adapters.md
    └── schemas/
        ├── edit_plan.schema.json
        ├── edl.schema.json
        ├── keep_list.schema.json
        ├── qa_report.schema.json
        ├── tool_envelope.schema.json
        ├── tools.schema.json
        └── word_item.schema.json
```

---

## Contributing & Support

- **Issues & Pull Requests:** Open an issue or PR at [mothe7/viral-reel-editor-skill](https://github.com/mothe7/viral-reel-editor-skill).
- **Support the Project:** Star the repository or sponsor via [GitHub Sponsors](https://github.com/sponsors/mothe7).
