# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1q-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1q-diagnostics.s`
Negative test for quadword tile stores `st1q`. It checks legal matrix names `za[0-15]{h|v}.q`, enforces `w12-w15`, requires the lane offset be exactly `0`, forbids predicate qualifiers, and requires indexed memory with `lsl #4`. Integration role is guarding the largest-tile store syntax; risk is that diagnostics around “immediate must be 0” are stricter than the range-style messages used by other widths.
