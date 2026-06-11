# Research: sources/mold/third-party/tbb/test/tbb/test_implicit_linkage_on_windows.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_implicit_linkage_on_windows.cpp`
- Purpose: validates Windows implicit linkage by forcing a real library symbol reference.
- Important symbols/configuration: uses `TBB_runtime_interface_version()` and compares against `TBB_INTERFACE_VERSION`.
- Dependencies: `tbb/version.h` and the Windows implicit-link setup from the library/toolchain.
- Integration role: packaging/linkage sanity test for Windows builds of vendored TBB.
- Risks: only meaningful on Windows toolchains; very narrow scope, so it detects linkage/version mismatch but not deeper runtime issues.
- Study notes: this is essentially a smoke test for pragma-based/default-library linkage behavior.
