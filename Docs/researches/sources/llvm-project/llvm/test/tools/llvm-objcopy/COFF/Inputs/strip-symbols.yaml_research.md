# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/strip-symbols.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/strip-symbols.yaml`
Purpose: COFF object fixture for symbol-stripping tests with relocations referencing symbols by index and by name. Important symbols/configuration: duplicate `.rdata` section names, relocations into both section symbols and external `foo`, and exported `mainfunc`. Dependencies/integration: challenges symbol-table rewrite logic to preserve relocation targets across stripping. Risks/study notes: duplicate section names make index-based symbol references easy to mishandle.
