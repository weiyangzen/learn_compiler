# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func-cfa-mistake.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func-cfa-mistake.s`
Single-function test that intentionally uses “wrong but present” CFA updates, expecting warnings rather than hard failures because detailed amount/register-change validation is not implemented yet. Study note: this file documents current validator limitations as much as intended behavior.
