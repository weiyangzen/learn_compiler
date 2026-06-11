# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64q-invalid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64q-invalid.s`
Small invalid-operands test for RV64 quad-precision conversions, specifically register-class mismatches between integer and FP operands on `fcvt.*.q`/`fcvt.q.*`. Its role is diagnostic stability for operand typing under `+q`; study note: no immediate or rounding-mode failures are covered here.
