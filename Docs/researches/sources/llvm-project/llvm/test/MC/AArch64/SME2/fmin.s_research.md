# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmin.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmin.s`
Purpose: positive MC coverage for SME2 `fmin`.

Important symbols/configuration: full encode/disassemble/feature-gate suite; exercises `.d`, `.h`, `.s`, 2-register and 4-register lists, scalar third operand, and list third operand. Encodings parallel `fmax.s` but with a distinct low opcode field.

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2.

Integration role: locks down the `fmin` opcode family and canonical pretty-printing.

Risks/study notes: this file is best read alongside `fmax.s`; the operand structure is nearly identical, so differences mostly isolate opcode selection rather than parser behavior.
