# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-2.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-2.s`
Purpose: regression for Intel/AT&T syntax switching and default no-operand x87 mnemonics. Important symbols/config: `.intel_syntax`, `.att_syntax`, `mov DWORD PTR [RSP - 4], ...`, and bare `fadd/fmul/fsub/fsubr/fdiv/fdivr` expected to print as pop variants. Integration role: tests syntax-mode state and mnemonic canonicalization in the printer; risk/study note: useful when debugging unexpected x87 pretty-print output.
