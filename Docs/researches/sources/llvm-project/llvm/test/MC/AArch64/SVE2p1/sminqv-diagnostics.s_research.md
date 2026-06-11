# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sminqv-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sminqv-diagnostics.s`
Purpose: negative validation for signed min reduction `sminqv`. Symbols/config: identical structural checks to `smaxqv-diagnostics` but for the min opcode. Deps/integration: keeps diagnostic behavior aligned across signed reduction mnemonics. Risks/study: important for consistency; likely to break if shared matcher predicates drift.
