# Research: sources/llvm-project/llvm/test/TableGen/AsmMatcherFullCustomConversionMethod.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/AsmMatcherFullCustomConversionMethod.td`
Purpose: checks asm-matcher emission when instructions use a fully custom `AsmMatchConverter`. Important symbols are `ArchInstruction` with `AsmMatchConverter = "ConvertInstr"` and the `CHECK` that `ConversionTable` has width 3 and only one signature row. Role: ensures custom conversion methods do not bloat or mis-shape matcher conversion tables. Risk/study note: a small generator change in signature counting or sentinel handling would break this test.
