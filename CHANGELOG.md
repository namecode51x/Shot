# Changelog

All notable changes to NameShot are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning is MAJOR.MINOR.PATCH.

## [0.1.2] — 2026-12-18

### Changed
- **Lighter, cleaner veil.** The dim layer outside the selection keeps 62 %
  of the captured pixels (was 40 %), blending toward the same near-black
  `BG`: the screen context stays readable and the overlay feels less heavy,
  while the selection still pops.
- **Faster session open.** The veil is written straight into the cached DIB
  section's bits (one pass over the frame, no intermediate allocation, no
  extra full-screen copy). The fallback veil `Vec` is no longer kept around
  when the DIB cache exists, so a capture session holds one full-screen
  buffer less.

### Verified
- Idle behaviour is unchanged and already optimal: no timers, no polling, no
  sockets — the message loop blocks in `GetMessage`, so background CPU is
  zero and all session buffers (frame, veil, DIB caches) are freed when the
  session closes.

## [0.1.1] — 2026-12-18

### Fixed
- **Keyboard nudges are fluid.** Moving or enlarging the selection with the
  arrow keys stuttered on large selections: every nudge repaint re-read the
  full-screen pixel buffers from RAM (dim layer + crisp frame) via
  `StretchDIBits`, twice per frame, at autorepeat rates. Both layers are now
  rasterised once per session into DIB sections and presented with fast
  `BitBlt`s (with a fallback to the previous path), so a nudge repaints only
  the changed band at GDI's accelerated speed.

### Changed
- Version bumped so the fixed build is distinguishable from the 0.1.0
  artifacts in `dist/`.

## [0.1.0] — 2026-12-18

First tagged build (tag `v0.1.0`, commit `474ff9e`).

### Fixed
- **Clipboard copy no longer fails sporadically.** `OpenClipboard` retries
  for ~40 ms before reporting an error — the clipboard is a shared global
  resource that clipboard managers and other apps hold for a few
  milliseconds at a time, so a single attempt failed intermittently even
  though nothing was wrong.
- **Copy is faster.** The PNG clipboard twin is encoded *before* the
  clipboard is opened, instead of while holding it: other apps are never
  stalled during the encode and the session-close confirmation comes sooner.
- Fixed a failing unit test (`platform::x11::eventmap::release_maps_fields`);
  the suite is green (120/120).

### Added
- README restructured (table of contents, feature sections, build and QA
  docs); corrupted trailing bytes removed.
- Test-build artifacts shipped in `dist/` (portable zip + standalone exe
  with checksums), cross-compiled with llvm-mingw (UCRT): icon embedded,
  system DLLs + UCRT only, no network code (objdump-verified).
