# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmax.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmax.s`
Purpose: positive encode/decode coverage for SME2 `fmax`.

Important symbols/configuration: standard MC/objdump/FileCheck round-trip suite; covers element widths `.d`, `.h`, `.s`, each in 2-register and 4-register list forms, with scalar third operand and vector-list third operand. Encodings differ systematically by element width and by whether the third operand is scalar or list.

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2.

Integration role: verifies opcode-space partitioning across widths and operand forms, plus canonical disassembly printing.

Risks/study notes: many cases intentionally reuse the same destination/source lists with different third operands, useful for studying which encoding bits correspond to operand-kind changes. Missing-SME2 `<unknown>` checks also defend disassembler feature gating.
