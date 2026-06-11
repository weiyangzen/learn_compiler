# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmaxnm.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmaxnm.s`
Purpose: positive encoding and printer coverage for SME2 `fmaxnm`.

Important symbols/configuration: same test harness pattern as `fmax.s`; covers `.d`, `.h`, `.s`, scalar-third-operand and list-third-operand forms, plus 4-register lists. Encodings differ from `fmax` by opcode bits while keeping the same operand layout.

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2.

Integration role: verifies the assembler/disassembler distinguish `fmaxnm` from nearby `fmax` encodings without changing syntax rules.

Risks/study notes: useful paired-study file with `fmax.s`; comparing corresponding encodings isolates the opcode delta for `nm` semantics.
