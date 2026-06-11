# Research: sources/mold/src/lto-win32.cc

Source group: `group-007379-729c9fa6e128`
Grouped report: `Docs/researches/groups/group-007379-729c9fa6e128_research.md`

## `sources/mold/src/lto-win32.cc`

- Purpose: Windows stub implementation for LTO support.
- Important symbols:
  - `read_lto_object()` immediately fatals with “LTO is not supported on Windows”.
  - `run_lto_plugin()` returns an empty vector; `lto_cleanup()` is a no-op.
- Dependencies: `mold.h`, `lto.h`.
- Integration role: preserves the same templated interface as Unix while explicitly disabling feature support.
- Risks: any Windows build using LTO inputs will fail at parse time.
- Study notes: behavior is intentionally explicit rather than silently ignoring IR inputs.
