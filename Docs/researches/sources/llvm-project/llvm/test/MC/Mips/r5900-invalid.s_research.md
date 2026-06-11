# Research: sources/llvm-project/llvm/test/MC/Mips/r5900-invalid.s

Source group: `group-006929-0c4bf49306ad`
Grouped report: `Docs/researches/groups/group-006929-0c4bf49306ad_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/r5900-invalid.s`
Negative MC test for the `r5900` CPU profile: it deliberately assembles unsupported MIPS III/FP instructions and checks they all fail with the generic “CPU feature not currently enabled” diagnostic. Important coverage is 64-bit mul/div (`dmult*`, `ddiv*`), LL/SC atomics, COP3 loads/stores, most FP compares, FP rounding ops, and all double-precision FP ops; the study point is that R5900 support is modeled as feature masking rather than custom diagnostics, so regressions would likely show up as accidental feature enablement.
