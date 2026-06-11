# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmaxnm-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmaxnm-diagnostics.s`
Purpose: negative diagnostics for SME2 `fmaxnm`, mirroring `fmax`.

Important symbols/configuration: validates invalid vector-list structure, invalid restricted scalar register, and suffix/register-class mismatch. Messages mirror `fmax` with the opcode name substituted.

Dependencies: `llvm-mc`, `FileCheck`, SME2.

Integration role: ensures the non-NaN-propagating max variant shares the same operand constraints and diagnostics as `fmax`.

Risks/study notes: because this file structurally mirrors `fmax-diagnostics.s`, drift between the two would indicate inconsistent matcher definitions across closely related instructions.
