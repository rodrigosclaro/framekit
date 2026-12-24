# FrameKit

> A lightweight, local-first, open-source video editor built for fast everyday editing.

FrameKit bridges the gap between heavy, complex open-source video editors and proprietary, subscription-based tools. Everything runs locally on your machine—no cloud uploads, no watermarks, and no vendor lock-in.

## Status

**Early Development** — A working browser prototype is included (`index.html`): local import, preview, trim in/out points and local WebM export. The desktop MVP (Tauri + React + TypeScript + FFmpeg) is next.

## Why FrameKit?

- **Local-First & Private:** Your media never leaves your computer.
- **Fast & Lightweight:** Built to open instantly and handle common edits without bogging down your system.
- **Focused Workflow:** Designed around the 20% of features used in 80% of edits—quick cuts, trimming, basic transitions, captions, and fast exports.
- **Open Source:** Community-driven and free forever under the MIT License.

## Planned Tech Stack

- **Desktop Shell / Core:** Tauri (Rust)
- **Frontend:** React + TypeScript
- **Media Engine:** FFmpeg (native bindings / CLI pipeline)
- **Preview Rendering:** HTML5 Canvas / WebGL

## Roadmap

- [x] Browser prototype: local import, preview, trim and export
- [ ] Project setup (Tauri + React + TypeScript)
- [ ] Basic media import and timeline state management
- [ ] Trim, split, and reorder clips
- [ ] Real-time preview playback
- [ ] FFmpeg export pipeline (MP4 / WebM)
- [ ] Audio waveforms & volume controls
- [ ] Automated local subtitles (Whisper integration)

## Contributing

Contributions, ideas, and feedback are welcome! See `CONTRIBUTING.md` and `ROADMAP.md` for good first issues and direction.

In the meantime, feel free to open an issue to suggest features or discuss architecture.

## License

This project is licensed under the [MIT License](LICENSE).
