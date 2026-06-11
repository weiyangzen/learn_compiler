# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func-missed-cfi-directive.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/single-func-missed-cfi-directive.s`
Negative case where `%rbp` is changed but no matching unwinding-rule update is provided before/after use. It isolates the validator’s “changed register used by unwinding rule but no directive” diagnostic.
