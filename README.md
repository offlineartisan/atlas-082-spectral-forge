# atlas-082-spectral-forge

**Bin furnace** · Blur and transform a spectrum in stages.

![Atlas 082 Bin furnace CLAP editor with Blur, Freeze, Smear and Pump controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Taikakim/spectral-forge](https://github.com/Taikakim/spectral-forge) (CC0-1.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Modular frequency-domain multi-FX (dynamics, blur, freeze, smear)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-082-spectral-forge/releases) page:

- **Linux (`x86_64`)**: `atlas-082-spectral-forge-linux-x86_64.clap.tar.gz` — extract `atlas-082-spectral-forge.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-082-spectral-forge-macos-arm64.clap.tar.gz` — extract `atlas-082-spectral-forge.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=82 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_082_spectral_forge.so` to `atlas-082-spectral-forge.clap`.
On macOS, package `target/release/libatlas_082_spectral_forge.dylib` into `atlas-082-spectral-forge.clap/Contents/MacOS/atlas-082-spectral-forge`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
