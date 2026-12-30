# atlas-149-midi-transposer

**Pedal chords** · Transpose, double and arpeggiate incoming notes.

![Atlas 149 Pedal chords Split-Flap editor with Interval, Inversion, Strum and Gate controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [stfufane/Midi-Transposer](https://github.com/stfufane/Midi-Transposer) (MIT) as a real-time stereo CLAP and VST3 plugin (Sampler / MIDI / Utility) with an embedded software-rendered Split-Flap UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Turns a single-foot MIDI bass pedal (like Roland PK5-A) into a chord + interval + arp trigger

## Download

Choose a format from [GitHub Releases](https://github.com/offlineartisan/atlas-149-midi-transposer/releases). Extract the archive and copy the entire file or bundle to the folder shown. Rescan in your host.

| Platform | CLAP | VST3 |
|---|---|---|
| Linux x86-64 | `~/.clap/` | `~/.vst3/` |
| macOS Apple silicon | `~/Library/Audio/Plug-Ins/CLAP/` | `~/Library/Audio/Plug-Ins/VST3/` |

The [complete VST3 suite](https://github.com/offlineartisan/gedk-atlas/releases) includes this device. Install either the suite or individual VST3s to avoid duplicate class IDs. The Mac builds are ad hoc signed and unnotarized. Gatekeeper may block downloaded bundles.

## Editor

The **Split-Flap** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use the [Atlas 0.5 build kit](https://github.com/offlineartisan/gedk-atlas/tree/659b10b50d8a095da327afb5d6cd53f6c7f653f0/build-kit) with Rust 1.95+ and Python 3.9+. From this checkout, run

```bash
git clone https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
git -C ../gedk-atlas checkout --detach 659b10b50d8a095da327afb5d6cd53f6c7f653f0
bash ../gedk-atlas/build-kit/build.sh .
```

The helper builds both formats in `dist/` using the pinned GEDK sources and dependencies.

## Built With

- [GEDK](https://github.com/offlineartisan/gedk) provides Rust DSP and UI controls.
- [Project credits](NOTICES.md) and [adapter licenses](ADAPTER-NOTICES.md)
