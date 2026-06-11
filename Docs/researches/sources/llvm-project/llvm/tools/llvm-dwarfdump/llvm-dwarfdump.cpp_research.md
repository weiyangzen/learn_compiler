# Research: sources/llvm-project/llvm/tools/llvm-dwarfdump/llvm-dwarfdump.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/llvm-dwarfdump.cpp`
- Purpose: main CLI for DWARF dumping, lookup, verification, source extraction, statistics, section sizes, and variable coverage.
- Important symbols/config: custom `cl::parser` specializations for `OffsetOption`/`BoolOption` support optional `=<offset>` flags; many `cl::opt/list/alias` declarations define the CLI surface; `getDumpOpts()` converts global flags into `DIDumpOptions`; `handleBuffer()/handleArchive()/handleFile()` normalize object/archive/fat-binary input handling; `dumpObjectFile()`, `verifyObjectFile()`, `collectObjectSources()`, `lookup()` implement mode-specific handlers.
- Dependencies/integration: central orchestrator for helpers in `llvm-dwarfdump.h`, `DWARFContext`, `ObjectFile`, `Archive`, Mach-O universal binaries, MC register info, and LLVM command-line/runtime utilities.
- Risks/study notes: heavy global-state option parsing; mode dispatch is mutually exclusive except variable-coverage baseline pass, which runs after main mode; some behaviors are explicitly partial (`lookup` section index TODO, `Diff` vs `Verbose` incompatible); recursive DIE/source scanning can be expensive.
