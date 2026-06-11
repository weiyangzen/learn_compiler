# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa-fp64.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa-fp64.s`
Positive encoding coverage for double-precision non-widening `fmopa` under `+sme-f64f64`, using many register/predicate combinations. This isolates the FP64 extension-specific opcode family from the broader SME file. Integration role is exact-byte regression for the FP64 matrix outer-product accumulate form.
