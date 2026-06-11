# Research: sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch_extension.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch_extension.s`
Positive smoke test for `.arch_extension lsfe`, again using `ldfadd` as the feature probe. It integrates extension directives with instruction eligibility. Study note: this is the extension-level analogue of the `.arch` and `.cpu` tests.
