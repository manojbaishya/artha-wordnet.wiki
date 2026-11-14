# Building Artha

[[Home]] | [[Testing]] | [[Contributing]] | [[Project-Plan]]

Artha is built exclusively with **xmake** (see `xmake.lua`). This document covers
building, installing and packaging locally. Nothing here is published
anywhere; the flatpak is for local testing only.

## Dependencies (`deps.json` — single source of truth)

`deps.json` (repo root) is the one authoritative dependency file:

* `pc_minimum` — minimum versions enforced at configure time (read-only
  `pkg-config --modversion` queries). `xmake.lua` reads this; no version list
  is duplicated there.
* `runtime` / `build_tool` / `flatpak` — the flatpak pins:
  `org.gnome.Platform`/`Sdk` 51 (the reference target system), the
  prebuilt xmake tool, and the from-source module pins (wordnet 3.0
  library, wordnet-dict 3.1 dictionary data).

`flatpak/org.artha.Artha.json` is **generated** from deps.json by
`python3 tools/gen_flatpak_manifest.py` (stdlib-only, no pip installs).
Never edit the generated manifest by hand. After changing deps.json:

```sh
python3 tools/gen_flatpak_manifest.py          # regenerate
python3 tools/gen_flatpak_manifest.py --check  # verify in sync (exit 1 if not)
```

The generated manifest is committed; `--check` is the drift guard.

## Prerequisites

* `xmake` >= 3.0 (this tree was verified with 3.1.2) and `pkg-config`
* A C compiler and the system development packages for:
  * `gtk4 >= 4.6`, `glib-2.0 >= 2.66`, `gmodule-2.0 >= 2.66`
  * `x11` (Xlib development headers; on Debian: `libx11-dev`)
  * WordNet development files (`wn.h` + `libwordnet`; on Debian: `wordnet-dev`)
* `dbus` is needed only transitively (GDBus lives in GLib); there is no
  `dbus-1`/`dbus-glib-1` build dependency.
* `libenchant-2` and `libnotify` are **not** build-time dependencies
  (loaded at runtime via `dlopen()`; Artha runs fine without them)

On hosts where linuxbrew's `ld`/`as`/`ar` shadow the system ones in
`PATH`, ensure `/usr/bin` is on `PATH` first, then invoke `xmake ...`.

## Build

```sh
xmake                 # configures and builds into ./sandbox
xmake f -m debug && xmake   # debug build
```

Artifacts stay inside the gitignored `sandbox/` directory:

    sandbox/linux/x86_64/release/artha

To run the binary without installing into the system, stage it locally:

```sh
xmake f --prefix="$PWD/sandbox/stage"
xmake
xmake install -o "$PWD/sandbox/stage"
./sandbox/stage/bin/artha
```

`xmake install` lays out:

    bin/artha  share/applications/org.artha.Artha.desktop
    share/artha/gui.glade  share/man/man1/artha.1
    share/pixmaps/artha.png  share/icons/hicolor/128x128/apps/org.artha.Artha.png
    share/metainfo/org.artha.Artha.metainfo.xml

## What the build does (and does not) to your system

* Dependencies are **not** upgraded, downloaded, replaced or installed.
  Only read-only pkg-config metadata queries are used.
* `libwni` (built from `src/wni.c`) is an xmake **static** target archived
  into the binary. No shared `libwni` is produced or installed.
* Nothing is installed to `/usr/local` and nothing is written to
  `~/.config/artha.conf` (use `sandbox/stage` as the prefix).

## Flatpak (local exploration)

`flatpak/org.artha.Artha.json` (generated from `deps.json`) builds Artha as
a flatpak for `org.gnome.Platform//51`. The flatpak target system is the
**reference environment**: GNOME 51 ships gtk4 4.24.1, glib-2.0 2.90.1 and
libx11 1.8.14.

See `BUILDING.md` in the repo for the full flatpak build/run commands and
the host hard requirements (`--disable-rofiles-fuse`, state/out dirs not on
`/tmp`, no `--filesystem=host`, etc.).

## What is not migrated / leftovers

* xmake is the only build system. `README` points here for build
  instructions.
* Windows (Win32) build: shared `libnotify.dll` from `src/libnotify.c`,
  **untested**. Global hotkeys are unavailable in the Windows build
  (GTK4 removed the window filters this used).
* `xmake install` does not install `libwni`.
