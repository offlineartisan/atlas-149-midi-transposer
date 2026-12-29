# atlas-149-midi-transposer

**Pedal chords** · Transpose, double and arpeggiate incoming notes.

![Atlas 149 Pedal chords Split-Flap CLAP editor with Interval, Inversion, Strum and Gate controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [stfufane/Midi-Transposer](https://github.com/stfufane/Midi-Transposer) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Split-Flap UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Turns a single-foot MIDI bass pedal (like Roland PK5-A) into a chord + interval + arp trigger

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-149-midi-transposer/releases) page:

- **Linux (`x86_64`)**: `atlas-149-midi-transposer-linux-x86_64.clap.tar.gz` — extract `atlas-149-midi-transposer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-149-midi-transposer-macos-arm64.clap.tar.gz` — extract `atlas-149-midi-transposer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Split-Flap** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
