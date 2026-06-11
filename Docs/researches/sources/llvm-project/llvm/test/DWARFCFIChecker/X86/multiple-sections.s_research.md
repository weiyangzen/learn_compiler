# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/multiple-sections.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/multiple-sections.s`
Negative test covering repeated `.cfi_startproc` blocks in one text section. It deliberately omits CFA updates after pushes in both frames so the validator must report both errors independently.
