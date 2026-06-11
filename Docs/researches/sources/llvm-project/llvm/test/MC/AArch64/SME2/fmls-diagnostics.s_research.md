# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmls-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmls-diagnostics.s`
Purpose: negative diagnostics for SME2 `fmls`, the subtract counterpart to `fmla`.

Important symbols/configuration: `RUN` uses `+sme2,+sme-f64f64`; cases mirror `fmla-diagnostics.s` for out-of-range indices, invalid select registers, invalid matrix suffixes, invalid `vgx` grouping, malformed vector lists, and element-type mismatches.

Dependencies: `llvm-mc`, `FileCheck`, SME2, `sme-f64f64`.

Integration role: maintains parity of operand validation between `fmla` and `fmls` so only opcode semantics differ.

Risks/study notes: there is no matching positive `fmls.s` in the provided prompt, so only diagnostic parity is visible here. Any divergence from `fmla-diagnostics.s` would likely be accidental unless the opcode family has genuinely different feature gating.
