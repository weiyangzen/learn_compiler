# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-bitwise-ops.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-bitwise-ops.s`
Purpose: regression for Intel-expression parsing of textual bitwise/arithmetic operators. Important symbols/config: `or/and/xor/not/shl/shr/mod` in mixed case, with precedence-sensitive examples inside instruction immediates. Integration role: exercises `ParseIntelExpr` rather than instruction encoding; risk/study note: this file is mostly about expression grammar and operator precedence, which is easy to regress independently of ISA work.
