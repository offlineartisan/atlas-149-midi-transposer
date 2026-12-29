# atlas-149-midi-transposer

**Pedal chords** · Transpose, double and arpeggiate incoming notes.

![Atlas 149 Pedal chords CLAP editor with Interval, Inversion, Strum and Gate controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [stfufane/Midi-Transposer](https://github.com/stfufane/Midi-Transposer) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Turns a single-foot MIDI bass pedal (like Roland PK5-A) into a chord + interval + arp trigger

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-149-midi-transposer/releases) page:

- **Linux (`x86_64`)**: `atlas-149-midi-transposer-linux-x86_64.clap.tar.gz` — extract `atlas-149-midi-transposer.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-149-midi-transposer-macos-arm64.clap.tar.gz` — extract `atlas-149-midi-transposer.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=149 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_149_midi_transposer.so` to `atlas-149-midi-transposer.clap`.
On macOS, package `target/release/libatlas_149_midi_transposer.dylib` into `atlas-149-midi-transposer.clap/Contents/MacOS/atlas-149-midi-transposer`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
