# AppImage for glibc 2.28

A standalone x86_64 AppImage that runs on **glibc 2.28 and newer** (RHEL/Rocky/AlmaLinux 8,
Debian 10 and their derivatives), built from any commit on demand, without a tag or the release
orchestration.

Upstream's own release has targeted the same glibc 2.28 floor since `release/linux/baseline.sh`
landed, so its AppImage runs on the same systems. This pipeline remains useful for building a
current `dev` (or any branch) by hand, from a fork, between releases.

## How it works

Linking records the glibc symbol versions of the glibc it links against, so the binaries must
be linked inside a glibc 2.28 environment. The whole build runs in an `almalinux:8.10`
container (glibc 2.28 exactly):

1. `build.sh` runs inside the container: system dependencies, the pinned Rust toolchain
   (`rust-toolchain.toml`), `cargo build --release`, the icons and the Linux x86_64 remote
   server, then linuxdeploy/appimagetool pack the AppImage with the libraries from the same
   environment (`Winc-<version>-linux-x64-glibc228.AppImage` plus its SHA-256 file).
2. Every binary and bundled library is audited: no glibc symbol version above 2.28 is allowed.
3. The AppImage is extracted and run right there (`winc --version`), inside glibc 2.28.
4. `verify.sh` runs in a **fresh, pristine** container with no build tooling and runs the
   packed AppImage, proving it works on a bare glibc 2.28 system.

## Run it

On GitHub (preferred): the workflow **Release · Linux x64 AppImage (glibc 2.28)**
(`.github/workflows/release-linux-appimage-glibc228.yml`) runs both container steps and
uploads the AppImage and its checksum as the artifact
`release-assets-linux-x64-appimage-glibc228`. Start it from the Actions tab (workflow_dispatch)
and pick the branch to build.

Locally, with Docker (on Apple Silicon the x86_64 container runs under emulation, slower than
CI):

```sh
bash release/linux/appimage-glibc228/run.sh
```

## What this AppImage leaves out

It carries only the **Linux x86_64** remote server (`usr/lib/winc/winc-server-Linux-x86_64`).
Upstream's AppImage ships all six host systems (Linux x86_64/aarch64, macOS arm64/x86_64,
Windows x86_64/aarch64), but the macOS and Windows servers need Apple's SDK and MSVC to link,
which a Linux-only build cannot provide. Connecting from this AppImage to a macOS, Windows or
Linux aarch64 host therefore has no server to upload. To work on every host, use upstream's
release build.

This build does not check for updates: the update channel and public key
(`WINC_UPDATE_CHANNELS`, `WINC_UPDATE_PUBLIC_KEY`) are not configured here, and without both
`updates::start` returns false. Rebuild from this pipeline to pick up new commits.

## Runtime requirements of the AppImage

The AppImage bundles the libraries it links (from the AlmaLinux 8 environment) except the core
glibc set and, by policy (as in the regular release), `libwayland-client`. The libraries loaded
at runtime (`libxkbcommon`, X11 client libraries, fontconfig) come from the host, and file
dialogs need `xdg-desktop-portal` with a file chooser backend. A desktop system with
glibc >= 2.28 provides all of them.
