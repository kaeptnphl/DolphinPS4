# Integration of the kaeptnphl fork fixes onto upstream v04.20

Branch: `integrate-v0420` (base: upstream `release/v04.20`, tag `v04.20` = `598a7d0`)

This replaces `docs/integration-v04.19.md`: the fork-specific fixes are now ported onto the
upstream v04.20 release code (JIT Lab v60.61, the code the official `DolphinPS4-v04.20.pkg`
was built from). Upstream `main` is a docs/settings-center line without the v04.17–v04.20
code changes, so `release/v04.20` is the code baseline; `FAQ.md` and `docs/CPU-OPTIONS.md`
are taken from upstream `main` (pure documentation).

## Fork fixes carried over

- **NFSv4 connections (issue #40):** `patches/libnfs-ps4.patch` — PS4 `sockaddr` family
  handling (`sa_family` instead of `ss_family`, which yielded `AF_FAMILY:16`) and EINTR
  retry in `poll()`. `patches/libsmb2-ps4.patch` — EINTR retry in `poll()`. Both patches
  are unchanged upstream between v04.19 and v04.20 and apply to the pinned libnfs revision
  `76132364...` (`scripts/build-netlibs.sh` rejects other revisions).
- **Build/link fix (issue #47):** `GImFontRtlReorder` defined locally (undefined symbol at
  link), inside `patches/dolphin-ps4.patch`.
- **USB gamepads (8BitDo GBros. in XInput mode and friends):** `usbpad/` (hotplug USB
  gamepad library), `probe-usb/` (sceUsbd diagnostic probe), `scripts/build-usb-probe.sh`,
  `scripts/build-usbpad-demo.sh`, and the `usbpad` integration inside
  `patches/dolphin-ps4.patch`: USB pads join the player DualShock 4 device, drive the XMB
  and the in-game menu (`ps4_pad_read`), and Classic Controller + Nunchuk work through a
  USB adapter (Wii Extension).
- `AGENTS.md`, `TODO.md`, `BUILDING.md` (network-library build section, probe-usb note).

## How `patches/dolphin-ps4.patch` was merged

The fork patch (v04.19 base) and the v04.20 patch both rewrite large parts of the same
patch file, so it was merged at the Dolphin source level instead of textually:

1. Three source trees were built from the base revision (`771fb154`, see `patches/BASE.txt`):
   base + v04.19 patch, base + fork patch, base + v04.20 patch.
2. The fork's source delta (v04.19 → fork) was applied onto the v04.20 tree with
   `git apply --3way`.
3. One conflict: `Source/Core/InputCommon/ControllerInterface/PS4Pad/PS4Pad.cpp`. v04.20
   added the hook-driven remote input block (`ps4_remote_buttons`/`ps4_remote_sticks`),
   the fork added the usbpad block in the same spot. Resolution: both blocks, remote
   first, then usbpad (so the USB merge starts from the buttons that include remote input).
4. The merged patch was regenerated with `git diff` against the base revision and
   round-trip verified: applying it to a clean base reproduces the merged tree exactly.

Everything else applied cleanly: the fork only adds files under
`Source/Core/InputCommon/ControllerInterface/PS4Pad/usbpad/`, v04.20 only adds
`PS4Hook.cpp/h` and changes `XFStructs.cpp`.

## Build (2026-12-19, emma)

- Version: `04.20` (`DOLPHIN_PS4_VERSION`; the version is embedded in the ELF with a
  fixed length, so it must have the `XX.YY` form)
- Title-ID: `DLPH00010` (Dolphin), content label `DOLPHINPS4000000`
- Built on emma (Debian), packaged as `IV0000-DLPH00010_00-DOLPHINPS4000000.pkg`
  (kept alongside as `DolphinPS4-v04.20-kaeptnphl.pkg`)
- 1261 targets compiled, linked cleanly, 59 compiler warnings (no errors). The fork fixes
  are inside the produced binary: `GImFontRtlReorder` locally defined (PS4Lang.cpp),
  usbpad linked into inputcommon, libnfs/libsmb2 with the EINTR/sa_family patches from
  the pinned revisions.
- Build command sequence (see `~/Developer/build_v0420.sh` on emma):
  `scripts/build-netlibs.sh`, `scripts/configure-dolphin.sh`, `scripts/build-dolphin.sh`
  (ninja), `scripts/package-dolphin.sh`, then the package was copied to the console's
  `/data/pkg/` over FTP (DirectPackageInstaller on the console).
- Follow-up: the scripts in this repository did not carry the executable bit; the first
  packaging run failed (`package-dolphin.sh: make-pkg.sh: Keine Berechtigung`). Fixed in
  the branch history; clone with `git clone -c core.fileMode=false` or `chmod +x scripts/*.sh`.