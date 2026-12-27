# atlas-007-airwin2rack

Airwindows Consolidated — hundreds of Airwindows FX in one plugin

## Background

Built from [baconpaul/airwin2rack](https://github.com/baconpaul/airwin2rack) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-007-airwin2rack/releases) page:

- **Linux (`x86_64`)**: `atlas-007-airwin2rack-linux-x86_64.clap.tar.gz` — extract `atlas-007-airwin2rack.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-007-airwin2rack-macos-arm64.clap.tar.gz` — extract `atlas-007-airwin2rack.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=7 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_007_airwin2rack.so` to `atlas-007-airwin2rack.clap`.
On macOS, package `target/release/libatlas_007_airwin2rack.dylib` into `atlas-007-airwin2rack.clap/Contents/MacOS/atlas-007-airwin2rack`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
