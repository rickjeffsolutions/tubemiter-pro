# CHANGELOG

All notable changes to TubeMiter Pro will be documented in this file.
Format loosely follows Keep a Changelog. "Loosely" because I am one person and it's 2am.

---

## [2.7.1] — 2026-07-14

### Fixed

- **Miter engine**: off-by-one in the cope angle interpolation table was producing cuts that were ~0.3° shallow on tubes above 50mm OD when the wall thickness crossed the 1.6mm threshold. Caught by Renata during a 44mm chainstay session. Apologies to anyone who got bad DXF exports since 2.7.0 shipped. (#TMP-504)
- **Chainstay clearance rounding**: the BB shell clearance value was being rounded to 0 decimal places before being passed into the miter calc instead of after. So like... the rounding was happening at the wrong step in the pipeline. Classic. This was ticket #TMP-498, open since May 9th, the one Dmitri kept insisting was "by design." It was not by design.
- **Heat lot parser**: regex was choking on heat lot strings that had a dash followed by a letter (e.g. `HL-2024-B12-C`). The `-C` suffix is apparently standard for Columbus Zona batches and we just... never handled it. Added a test fixture for this. ¿por qué no lo hicimos antes? no sé.
- **Customer notification queue**: emails were being enqueued twice when a job transitioned from `PENDING_REVIEW` to `APPROVED` in under 400ms (race condition in the status watcher). Added a dedup key based on job ID + transition type. Should fix the complaints about double-emails. (#TMP-501)

### Improved

- Miter preview renders ~18% faster on large tube sets after removing a redundant mesh rebuild step that was happening unconditionally. I don't know why it was there. The git blame points to me in 2023 so, sure, past me, great work.
- Heat lot parser now emits a warning log entry (not a hard error) when it encounters an unknown suffix, instead of silently dropping the batch.
- Chainstay clearance field in the UI now shows 2 decimal places consistently. Before it was sometimes 1, sometimes 2, depending on which code path set it. Pas très sérieux.

### Notes

- v2.7.0 DXF exports for tubes >50mm OD should be re-run. I'll send a note to the mailing list.
- The notification queue fix is in `src/jobs/notifier.rs` — if anyone is running a fork and patching that file, heads up.

---

## [2.7.0] — 2026-06-22

### Added

- Heat lot tracking in job metadata (finally). Parser supports Columbus, True Temper, and Reynolds lot formats. Dedacai support is... pending. #TMP-477
- Customer notification queue with configurable delay (default 60s, configurable in `tubemiter.toml`)
- Export to Autodesk DXF 2018 format in addition to existing 2013

### Fixed

- Chainstay clearance dialog was not saving values on first open (#TMP-481)
- BB shell dropdown was showing phantom entries after clearing a saved profile

### Changed

- Minimum supported Rust toolchain bumped to 1.78. Sorry if this breaks anyone's ancient CI. It was blocking two dependency updates we really needed.

---

## [2.6.4] — 2026-04-03

### Fixed

- Critical: miter angle calculation for compound cuts at angles >75° was using the wrong trig branch. How this survived testing I genuinely do not know. (#TMP-462)
- Memory leak in the SVG renderer (only showed up after ~200 consecutive exports without restarting — nobody hit it except Hana's stress test rig)

---

## [2.6.3] — 2026-02-17

### Fixed

- Tube OD presets for 4130 chromoly weren't loading from the bundled presets file on Windows paths with spaces in them. Classic Windows path bug. (#TMP-451)
- Dark mode label contrast on the cope angle slider was illegible. (#TMP-453 — thanks Jakob for the screenshot)

---

## [2.6.2] — 2025-12-01

### Fixed

- Installer was not creating the config directory on fresh Linux installs (#TMP-440)

### Changed

- License check timeout bumped from 5s to 12s. The activation server is slow sometimes. Not ideal, Fatima is aware.

---

## [2.6.1] — 2025-10-14

### Fixed

- Regression from 2.6.0: profile import was silently ignoring the `bend_radius` field

---

## [2.6.0] — 2025-09-30

### Added

- Profile import/export (JSON format, documented in `docs/profiles.md`)
- Initial support for ovalized tube cross-sections — считайте это экспериментальным, may have edge cases

### Changed

- Rewrote the miter engine core. Should be faster and more correct. Famous last words.

---

## [2.5.x] and earlier

See `CHANGELOG_legacy.md`. I stopped maintaining one file around the 2.4 era and it got messy. TODO: backfill this properly — blocked since March 2025, low priority.