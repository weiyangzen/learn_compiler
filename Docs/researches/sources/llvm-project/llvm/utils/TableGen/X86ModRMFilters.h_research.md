# Research: sources/llvm-project/llvm/utils/TableGen/X86ModRMFilters.h

Source group: `group-007284-803a15dca8ef`
Grouped report: `Docs/researches/groups/group-007284-803a15dca8ef_research.md`

## `sources/llvm-project/llvm/utils/TableGen/X86ModRMFilters.h`
Purpose: defines the polymorphic predicates used by the X86 disassembler table builder to decide which ModR/M byte values map to an instruction. Important symbols: abstract `ModRMFilter` plus concrete `DumbFilter`, `ModFilter`, `ExtendedFilter`, `ExtendedRMFilter`, and `ExactFilter`, each implementing `accepts(uint8_t)` with a different bit-pattern rule. Integration/risk/study notes: these filters are small but central to decode-table population in `X86DisassemblerTables`; correctness depends on the exact bit tests, and `ExtendedRMFilter` intentionally only accepts register-form (`mod == 11`) matches, which is easy to miss when debugging decode holes.
