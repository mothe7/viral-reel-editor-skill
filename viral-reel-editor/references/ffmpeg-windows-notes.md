# Reference: Cross-Platform, Windows & FFmpeg 9 Notes

- **Windows Store `python3.exe` alias stub:** Standard Windows installs use `python` or `py -3`; `python3` often hits `Microsoft\WindowsApps\python3.exe`. Always invoke `python`.
- **PowerShell 5.1 syntax:** Do not use bash `&&`, heredocs, or `$(...)`. Use `;` and pass complex JSON payloads via `--args-file path\to\args.json`.
- **FFmpeg 9.0+ `-filter_complex_script` removal:** FFmpeg 9.0+ replaced `-filter_complex_script <file>` with `-/filter_complex <file>` (FFmpeg 7+). The `viral-reel-editor` engine detects the right flag automatically to avoid the Windows 32,767-char CLI limit.
- **FFmpeg 9.0+ `-filters` output format:** Filter flags switched from 3 columns to 2 columns (`..`, `.S`). `toolcheck.py` matches `[TSC.|]{2,4}`.
- **Windows `subtitles=` path escaping:** Escape backslashes and drive colons (`C\:/path/to/caps.ass`). Handled automatically by `engine.ffmpeg.escape_ffmpeg_filter_path()`.
- **Tamil / Hindi / Tanglish captions:** Verify `complex_script_shaping: true` (`libass` + `libharfbuzz` + `libfribidi`) in `vre check`, install Noto Sans Tamil / Devanagari fonts, and pass explicit `language` to `transcribe_audio`.
- **macOS & Linux status:** Code uses `pathlib`, `os.pathsep`, `platformdirs`/XDG fallbacks, and UTF-8 everywhere, though runtime CI verification on macOS and Linux is still pending in `v0.1.0-alpha`.
