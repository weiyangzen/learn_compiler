# Research: sources/mold/third-party/tbb/integration/mac/env/vars.sh

Source group: `group-007405-d979ff34bd2b`
Grouped report: `Docs/researches/groups/group-007405-d979ff34bd2b_research.md`

## `sources/mold/third-party/tbb/integration/mac/env/vars.sh`
- Purpose: macOS counterpart of the Linux env script; sets up oneTBB include/library environment for sourced shells.
- Important symbols/configuration: same script-path and source-detection helpers as Linux version; `LIBTBB_NAME=libtbb.dylib`; exports `DYLD_LIBRARY_PATH` instead of `LD_LIBRARY_PATH`.
- Dependencies/integration role: integrates oneTBB with compiler, loader, CMake, and pkg-config discovery on macOS.
- Risks/study notes: shares the same shell-detection complexity; relies on `DYLD_LIBRARY_PATH`, which modern macOS tooling can treat specially.
