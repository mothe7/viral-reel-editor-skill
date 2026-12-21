# Reference: The 13 Built-In Reel Formats (A1–A13)

All formats start from normalized CFR video (default 1080×1920, 30 fps), respect the safe zone (top >= 230, bottom <= 1440, sides >= 40, right rail x > 980 from y >= 1155), keep captions on, and use real claims/assets only.

| ID | Slug | Purpose | Cutout? | Engine(s) | Key Rule |
|---|---|---|---|---|---|
| A1 | `trial-reels` | Hook/visual/grade A/B/C test | No | FFmpeg | Shared body rendered once; vary ONE opener variable (`_v1a/_v1b/_v1c`), concat `-c copy`. |
| A2 | `split-screen` | Tutorial step (top visual, bottom speaker) | No | FFmpeg | Two 1080×960 panels via `vstack`; label at y >= 260; eyes near y 1150. |
| A3 | `explainer` | One point, <=4 items, or before→after swap | No | FFmpeg / Remotion | Max 4 items (<=6 words, 64–96 px) in upper/chest band; accent last item. |
| A4 | `storytelling` | Mini story (situation, action, result) | No | FFmpeg / Remotion | Title + 3 sequential 900 px cards in upper band (y 260–700). |
| A5 | `behind-the-person` | Giant keyword/stat behind speaker | Yes | FFmpeg / Remotion | `top = head_top + 0.15*S - 0.72*S`; >=70% letter visible; fallback front/chest. |
| A6 | `ranking-list` | Countdown stack or S–D tier list | No | FFmpeg / Remotion / HyperFrames | 3–5 items, badge + <=4 words; highlight active item 1 s then stack. |
| A7 | `orbit-reel` | Tiles orbiting behind/front of head | Yes | HyperFrames / Remotion | Dual back/front 190×338 tiles on ellipse; swap at extremes; `@handle` credits. |
| A8 | `picture-stack` | Tilted proof images piling on nouns | No | FFmpeg / Remotion | Max 5 images rotated -7° to +6°, bottom <= y 1440, alpha fade or spring pop. |
| A9 | `visual-notes` | Handwritten notes, underlines, arrows | No | HyperFrames / Remotion / FFmpeg | Caveat 600, 1–3 side-band notes, `stroke-dashoffset` or growing `drawbox`. |
| A10 | `scene-switch` | Same line across 2–4 beat-synced scenes | No | FFmpeg | `fadewhite` 0.12 s (<=3 flashes/s), 1.05 punch, whoosh SFX, locked eye line. |
| A11 | `shape-shift` | 1–2 brand shapes morphing on the beat | Optional | HyperFrames / Remotion | Morph `border-radius`/`clip-path`/SVG `d` (60→30 fps); preserve caption contrast. |
| A12 | `animated-chart` | Zero-based bars/lines + count-up | No | Remotion / HyperFrames / FFmpeg | Real cited numbers only; visible source credit; bars always start at zero. |
| A13 | `loop-cover` | 2–3 s seamless MP4 + palette GIF loop | No | FFmpeg / Remotion / HyperFrames | Keep face static; ping-pong or sine loop; GIF 540×960, 15 fps, <= ~8 MB. |
