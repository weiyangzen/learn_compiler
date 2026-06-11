# Research: sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelLowering.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MSP430ISelLowering.cpp`
Central lowering file: configures operation legality, custom-lowers symbols/branches/selects/shifts/frameaddr/returnaddr/varargs/jump tables, implements calling-convention analysis, and expands custom inserter pseudos for shifts and selects by building CFG diamonds/loops. Important symbols include `AnalyzeArguments`, `LowerCCCArguments`, `LowerCCCCallTo`, `EmitCMP`, `LowerSETCC`, and `EmitShiftInstr`; study this first for ABI and IR-to-machine behavior, because many nontrivial MSP430 semantics live here rather than in TableGen.
