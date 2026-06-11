# Research: sources/perfetto/src/base/subprocess.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/subprocess.cc`
Common, platform-agnostic `Subprocess` pieces: move operations, destructor cleanup, synchronous `Call`, and command-string rendering. Important symbols are `Subprocess::Args`, `MovableState`, `Call`, and RAII kill-on-destruction semantics; platform-specific execution is delegated to `subprocess_posix.cc`/`subprocess_windows.cc`. Risk/study point: move construction manually reconstructs the moved-from object and assumes layout parity with a tuple via `static_assert`, so header changes to member layout are sensitive.
