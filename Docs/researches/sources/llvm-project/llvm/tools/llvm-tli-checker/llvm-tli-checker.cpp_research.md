# Research: sources/llvm-project/llvm/tools/llvm-tli-checker/llvm-tli-checker.cpp

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-tli-checker/llvm-tli-checker.cpp`
- Compares `TargetLibraryInfo` availability against exported symbols found in SDK libraries or archives. It can dump TLI entries, aggregate libraries together or separately, and report at summary/discrepancy/full detail levels.
- Important symbols: `SDKNameMap`, `maybeInsertSymbol`, `populateFromObject`, `populateFromArchive`, `reportNumberOfEntries`, and report counters for match/mismatch categories. Dependencies include `TargetLibraryInfo`, ELF object/archive APIs, demangling for nicer names, and generated opts. Risks/study notes: implementation only supports ELF when scraping symbols; “SDK has symbol” is string-name based against TLI standard names, so custom target/library conventions outside that mapping are invisible.
