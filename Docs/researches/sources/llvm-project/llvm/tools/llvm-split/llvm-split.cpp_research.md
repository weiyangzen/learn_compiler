# Research: sources/llvm-project/llvm/tools/llvm-split/llvm-split.cpp

Source group: `group-007217-1b822b57676c`
Grouped report: `Docs/researches/groups/group-007217-1b822b57676c_research.md`

## `sources/llvm-project/llvm/tools/llvm-split/llvm-split.cpp`
- Test utility for LLVM module splitting. Supports generic `SplitModule`, target-specific `TargetMachine::splitModule`, and category-based splitting by kernel or attribute with optional LLVM assembly output.
- Important symbols: `EntryPointCategorizer`, `cleanupModule`, `runSplitModuleByCategory`, `HandleModulePart`, and CLI flags like `--preserve-locals`, `--round-robin`, `--split-by-category`, `--category-attribute`, `-S`. Dependencies include verifier, pass manager, `GlobalDCEPass`, target registry, and split utilities. Risks/study notes: category splitting only considers kernel entry points; target-machine mode ignores some generic flags and warns; output naming differs between generic split (`OutputFilename + index`) and category split (`OutputFilename_ID.{bc,ll}`), which is worth noticing for automation.
