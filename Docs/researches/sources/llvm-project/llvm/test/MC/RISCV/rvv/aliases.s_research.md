# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/aliases.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/aliases.s`
Purpose: alias coverage for RVV assembler/parser and pretty-printer, explicitly comparing default alias printing with `--M no-aliases`. Important symbols/configuration are the `ALIAS` and `NO-ALIAS` FileCheck prefixes plus `-mattr +v` and `+d`, which gate vector and FP-related aliases such as `vwcvt*`, `vneg`, `vfneg`, `vfabs`, mask aliases, load/store aliases, and renamed reductions (`vfredsum` -> `vfredusum`). Integration role: verifies round-trip spelling normalization and proves many user-facing mnemonics are implemented as exact encodings of canonical base instructions. Risks/study notes: this file is especially sensitive to spec churn and alias-policy changes because several checks depend on operand reordering, immediate rewriting (`16` -> `15`), or expansion to different canonical mnemonics.
