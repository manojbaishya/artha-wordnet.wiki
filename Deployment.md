# Deployment

## Deployment targets

Artha is a GTK4 application built for standard consumer desktops:

| Platform | Toolkit | Packaging | Notes |
|----------|---------|-----------|-------|
| Linux | GTK4 + GLib | GitHub release binary, Flatpak | x86_64; system libs located via read-only `pkg-config` queries |
| Windows | GTK4 (Win32) | GitHub release binary | Shared `libnotify.dll` from `src/libnotify.c`; global hotkeys unavailable (GTK4 removed the window filters this used) |
| macOS | GTK4 (Quartz) | GitHub release binary | Untested; community contribution welcome |

## How consumers obtain Artha

Artha is distributed as **versioned release assets** attached to GitHub Releases:

https://github.com/manojbaishya/artha-wordnet/releases

Each release carries a Git tag (e.g. `v1.1.0`) and the following assets:

* Platform binaries (Linux / Windows / macOS)
* SHA-256 checksums for every asset
* Flatpak bundle (where built)
* Release notes describing changes since the previous tag

Consumers download the asset for their platform from the tag they want — no package manager, no system repository, and no root required.

## Installation model (no system changes)

* Nothing is installed to `/usr/local`.
* Nothing is written to `~/.config/artha.conf` (scratch `HOME`/`XDG_*` directories are used at runtime).
* Nothing is downloaded or replaced at build time; dependencies are located by read-only `pkg-config --modversion` queries (`pc_minimum` in `deps.json`).
* On hosts where linuxbrew shadows the system toolchain in `PATH`, ensure `/usr/bin` precedes it on `PATH` before running builds.

## What ships per release

* `artha` binary
* `share/applications/org.artha.Artha.desktop`
* `share/artha/gui.glade`
* `share/man/man1/artha.1`
* `share/pixmaps/artha.png` / `share/icons/hicolor/128x128/apps/org.artha.Artha.png`
* `share/metainfo/org.artha.Artha.metainfo.xml`
* Flatpak manifest: `flatpak/org.artha.Artha.json` (generated from `deps.json` via `tools/gen_flatpak_manifest.py`)

## Verification

Verify the SHA-256 checksums listed on the release page before executing any downloaded binary.

## Wiki navigation

[[Home]] | [[Building]] | [[Testing]] | [[Contributing]] | [[Project-Plan]] | [[Release-Strategy]]
