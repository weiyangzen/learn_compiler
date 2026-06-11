# Research: sources/llvm-project/llvm/test/DWARFCFIChecker/X86/cfa-corner-cases.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DWARFCFIChecker/X86/cfa-corner-cases.s`
Assembly negative test for DWARF CFI validation around CFA/register updates. It intentionally mismatches stack-pointer changes and `.cfi_adjust_cfa_offset`, expecting precise diagnostics; integration is `llvm-mc --validate-cfi` plus plain assembly mode to ensure the source still assembles.
