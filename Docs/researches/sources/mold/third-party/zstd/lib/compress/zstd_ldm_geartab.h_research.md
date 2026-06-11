# Research: sources/mold/third-party/zstd/lib/compress/zstd_ldm_geartab.h

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_ldm_geartab.h`
- Purpose: Provides the 256-entry constant gear-hash lookup table used by LDM rolling split detection.
- Important symbols/config:
  - `ZSTD_ldm_gearTab[256]`: `U64` table marked `UNUSED_ATTR`.
- Dependencies: Includes compiler/memory headers for `UNUSED_ATTR` and `U64`.
- Integration role: Pure data dependency for `ZSTD_ldm_gear_reset()` / `ZSTD_ldm_gear_feed()` in `zstd_ldm.c`.
- Risks:
  - Table quality directly affects split-point distribution; any accidental change alters LDM behavior globally.
  - Header-defined `static` table duplicates per translation unit including it, though here it is intended for internal use.
- Study notes: No logic here; only relevant when validating rolling-hash determinism or reproducing split decisions.
