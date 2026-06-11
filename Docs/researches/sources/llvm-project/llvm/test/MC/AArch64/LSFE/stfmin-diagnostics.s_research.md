# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmin-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmin-diagnostics.s`
Negative checks for `stfmin`/`stbfmin` and their `l` forms. Like sibling files, it defines the legal address form and rejects width mismatches, especially BF16 misuse. Integration role is semantic validation for the store min family.
