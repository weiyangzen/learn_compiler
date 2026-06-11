# Research: sources/llvm-project/llvm/tools/llvm-dwp/llvm-dwp.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwp/llvm-dwp.cpp`
- Purpose: CLI that gathers `.dwo` paths from direct inputs and/or executable DWARF references, then writes a `.dwp` package.
- Important symbols: `getDWOFilenames()` walks compile units, reading `DW_AT_dwo_name` and `DW_AT_comp_dir`; `llvm_dwp_main()` parses options, resolves overflow/promotion policies, optionally reorders DWO files in soft-stop mode with `--prioritize-discard-path`, and invokes `write()` on `DWPWriter`.
- Dependencies/integration: uses LLVM `DWP` library types (`DWPWriter`, `OnCuIndexOverflow`, `Dwarf64StrOffsetsPromotion`), `DWARFContext`, `ObjectFile`, filesystem helpers, and generated option tables.
- Risks/study notes: global statics hold parsed options; canonical-path logic for discard prioritization silently ignores invalid real paths with a warning; absent DWO references in executables are treated as a warning + success exit.
