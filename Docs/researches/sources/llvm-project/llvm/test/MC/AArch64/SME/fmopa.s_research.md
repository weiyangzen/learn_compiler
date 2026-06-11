# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa.s`
Positive master test for `fmopa` under base SME, split into widening `.s <- .h,.h` and non-widening `.s <- .s,.s` sections. The file verifies exact encodings, feature gating, unknown-disassembly behavior, and round-trip re-encoding across many operand combinations. Integration role is central MC coverage for SME floating matrix outer products; study note: compare it with `fmopa-fp64.s` to separate base-SME and `sme-f64f64` behavior.
