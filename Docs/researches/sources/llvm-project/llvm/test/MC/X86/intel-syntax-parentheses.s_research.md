# Research: sources/llvm-project/llvm/test/MC/X86/intel-syntax-parentheses.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/intel-syntax-parentheses.s`
Purpose: regression around nested parentheses/brackets in Intel expressions. Important symbols/config: invalid `[(label + rsi) + rip]` and valid `[(rax + rdi) + 1]`. Integration role: parser-only expression-structure test; risk/study note: helpful for understanding where symbol+register combinations stop being encodable addresses.
