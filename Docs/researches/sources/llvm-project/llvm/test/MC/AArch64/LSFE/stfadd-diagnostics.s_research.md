# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfadd-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfadd-diagnostics.s`
Negative validation for store-form LSFE instructions `stfadd`/`stbfadd` and their `l` variants. It checks that only `[xN]`/`[sp]` style addressing is accepted and that BF16 store forms only allow half-precision operands. Integration role is semantic coverage of the store-only half of the LSFE add family.
