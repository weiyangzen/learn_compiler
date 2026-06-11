# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/sve-while-instructions.s

Source group: `group-007033-7e44125f940c`
Grouped report: `Docs/researches/groups/group-007033-7e44125f940c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/sve-while-instructions.s`
- Purpose: minimal focused input file for SVE `while*` predicates and related loop-control instructions.
- Important symbols/configuration: contains only `whilege`, `whilegt`, `whilehi`, `whilehs`, `whilerw`, and `whilewr`, all in `.b` predicate form with 64-bit GPR operands.
- Dependencies: depends on AArch64 SVE predicate-generation syntax and on `llvm-mca`/assembler support for both compare-style `while*` and pointer-walk `whilerw`/`whilewr` forms.
- Integration role: narrower companion to the large SVE corpus, useful when a test needs only the `while` family instead of the full instruction set.
- Risks: very small sample set, so it validates mnemonic presence more than full operand-space coverage; only `.b` element width is represented here.
- Study notes: this file isolates the `while` family likely because those mnemonics are semantically related but structurally distinct: condition-based predicate creation vs read/write progress predicates.
