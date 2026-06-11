# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmaxnm-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmaxnm-diagnostics.s`
Negative coverage for `ldfmaxnm`/`ldbfmaxnm` and their memory-ordering suffixes. It uses the same invalid-width and invalid-address patterns as the other LSFE diagnostic files, ensuring NaN-handling variants do not accidentally diverge in operand validation. Integration role is semantic consistency for the “maximum-number” family.
