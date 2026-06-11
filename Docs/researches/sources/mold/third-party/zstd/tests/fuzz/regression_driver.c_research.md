# Research: sources/mold/third-party/zstd/tests/fuzz/regression_driver.c

Source group: `group-007451-38639d6466bc`
Grouped report: `Docs/researches/groups/group-007451-38639d6466bc_research.md`

## `sources/mold/third-party/zstd/tests/fuzz/regression_driver.c`
- Purpose: standalone regression harness that feeds files from disk into a libFuzzer-style `LLVMFuzzerTestOneInput()`.
- Important symbols/configuration:
  - `kMaxFileSize = 1 << 27` caps input at 128 MiB.
  - `UTIL_createExpandedFNT()` or `UTIL_createFNT_fromROTable()` builds the file list depending on `UTIL_HAS_CREATEFILELIST`.
  - Tracks `ret` separately from number tested so missing/non-regular files cause failure exit without aborting the run.
- Dependencies: `fuzz.h` for the fuzz target entry point, `fuzz_helpers.h` for assertions, `util.h` for file enumeration and size helpers.
- Integration role: lets saved corpus/regression files be replayed without libFuzzer infrastructure; useful for CI or manual triage.
- Risks:
  - No isolation between files; a stateful fuzz target can carry context across corpus entries.
  - It assumes the target’s side effects are safe across repeated calls.
- Study notes: this is generic glue, not Zstd-specific logic; behavior mainly depends on the linked target and `util` portability layer.
