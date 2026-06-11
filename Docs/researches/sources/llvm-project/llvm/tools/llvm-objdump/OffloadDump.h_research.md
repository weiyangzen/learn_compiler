# Research: sources/llvm-project/llvm/tools/llvm-objdump/OffloadDump.h

Source group: `group-007208-f82e7f1a6b0c`
Grouped report: `Docs/researches/groups/group-007208-f82e7f1a6b0c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/OffloadDump.h`
- Purpose: header for offloading dump entry points.
- Important symbols: `dumpOffloadSections`, `dumpOffloadBinary`, `dumpOffloadBundleFatBinary`.
- Dependencies: `ObjectFile`, `OffloadBinary`, `OffloadBundle`.
- Integration role: consumed by `llvm-objdump.cpp` and implemented in `OffloadDump.cpp`; keeps offloading support isolated from the main driver.
- Risks: narrow API surface means filtering/policy is pushed into implementation; callers only choose an object plus optional `ArchName`.
- Study notes: useful as the top-level map of offloading features supported by this tool.
