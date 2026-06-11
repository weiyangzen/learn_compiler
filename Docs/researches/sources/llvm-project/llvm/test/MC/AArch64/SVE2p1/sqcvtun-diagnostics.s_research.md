# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtun-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sqcvtun-diagnostics.s`
Purpose: negative coverage for signed-to-unsigned saturating narrow convert `sqcvtun`. Symbols/config: same tuple/width validations as `sqcvtn`, but unsigned destination semantics. Deps/integration: keeps parser/type checks aligned between the signed and mixed signedness variants. Risks/study: useful for confirming only the opcode, not the operand model, changes.
