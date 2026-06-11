# Research: sources/mold/third-party/blake3/c/dependencies/tbb/CMakeLists.txt

Source group: `group-007388-0470e2238b37`
Grouped report: `Docs/researches/groups/group-007388-0470e2238b37_research.md`

## `sources/mold/third-party/blake3/c/dependencies/tbb/CMakeLists.txt`
- Purpose: find or optionally fetch oneTBB for parallel hashing support.
- Important configuration: `find_package(TBB 2021.11.0 QUIET)` first; if not found and `BLAKE3_FETCH_TBB` is on, it uses `FetchContent` to clone oneTBB at commit `0c0ff192...` (commented as `v2022.0.0`). It also forces C99 and C++20 settings and disables TBB tests/malloc.
- Dependencies: network/git availability for fetch path; CMake >= 3.11 for `FetchContent`.
- Integration role: enables self-contained TBB-enabled builds when the system package is absent.
- Risks: fetched version comment and minimum `find_package` version are different generations; that may be intentional but deserves attention. Setting global language standards/options inside a dependency file can affect parent projects.
- Study notes: the use of pinned commit plus `GIT_SHALLOW TRUE` favors reproducibility over tracking releases.
