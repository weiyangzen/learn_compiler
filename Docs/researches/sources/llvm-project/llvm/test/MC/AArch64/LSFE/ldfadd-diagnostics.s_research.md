# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfadd-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfadd-diagnostics.s`
Large negative suite for LSFE `ldfadd`/`ldbfadd` and their `a/al/l` memory-ordering variants. It enforces matching FP register widths, 64-bit base registers only, and no extra address offsets, so it doubles as a compact specification of the legal operand shape. Integration role is semantic validation for the whole add-family; risk is duplicated diagnostics becoming inconsistent across ordering suffixes.
