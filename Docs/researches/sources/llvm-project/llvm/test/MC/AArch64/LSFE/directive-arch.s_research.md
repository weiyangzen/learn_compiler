# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch.s`
Positive directive smoke test for `.arch armv9.6-a+lsfe`, using `ldfadd` as a minimal proof that the architecture string enables LSFE instructions. It depends only on feature parsing and instruction availability, not byte encodings. Integration role is directive-to-feature wiring.
