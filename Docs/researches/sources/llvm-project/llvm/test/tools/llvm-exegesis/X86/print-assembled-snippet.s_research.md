# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/print-assembled-snippet.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/print-assembled-snippet.s`
Purpose: verifies `assembled_snippet` hex across Linux and Windows x86_64 triples. Important bits: snippet `leaq (%rdi,%rsi), %rax`, explicit `DEFREG`s, and different expected bytes on Windows due to extra prologue/epilogue (`push/pop` of callee-saved regs). Dependencies/integration: object-byte extraction plus platform ABI differences. Risks/study notes: this is a strong ABI-sensitive test.
