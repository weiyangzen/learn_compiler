# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmin-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmin-diagnostics.s`
Purpose: negative diagnostics for SME2 `fmin`.

Important symbols/configuration: tests the same operand families as `fmax-diagnostics.s`: invalid list shape, restricted scalar register, and suffix mismatch producing restricted-register diagnostics for `.h` forms.

Dependencies: `llvm-mc`, `FileCheck`, SME2.

Integration role: preserves consistency of validation rules across min/max instruction families.

Risks/study notes: again, matcher ordering influences whether a bad suffix is surfaced as a register-class error. This matters for diagnostic stability more than encoding behavior.
