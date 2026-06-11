# Research: sources/mold/third-party/blake3/c/cmake/BLAKE3/Examples.cmake

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/cmake/BLAKE3/Examples.cmake`
- Purpose: registers example executables for non-Windows builds.
- Important configuration: always builds `blake3-example` from `example.c`; conditionally builds `blake3-example-tbb` when `BLAKE3_USE_TBB` is enabled.
- Dependencies: links both examples against the `blake3` target and installs them.
- Integration role: documentation/demo entrypoints rather than test infrastructure.
- Risks: examples are entirely skipped on Windows, so portability of example code is not exercised there.
- Study notes: this file is intentionally minimal; real build policy lives elsewhere.
