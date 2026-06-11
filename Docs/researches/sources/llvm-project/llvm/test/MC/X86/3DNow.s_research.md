# Research: sources/llvm-project/llvm/test/MC/X86/3DNow.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/X86/3DNow.s`
Purpose: encoding coverage for legacy 3DNow! and related instructions plus `prefetch*` and `femms`. Important symbols are the instructions themselves; `llvm-mc --show-encoding` and `FileCheck` pin opcode bytes for register and memory forms in AT&T syntax. Risk: exact byte expectations make this sensitive to any encoder-table change. Study note: useful as a compact catalog of the unusual `0x0f 0x0f ... imm8` 3DNow! encoding pattern.
