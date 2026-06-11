# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_die_range.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_die_range.yaml`
Purpose: negative test for a subprogram with invalid `low_pc/high_pc` ordering. The setup is a CU with one child subprogram named `main` whose range is `0x1000-0x0900`; integration is non-parented range sanity checking on child DIEs, and this is a simpler counterpart to parent containment tests elsewhere in the suite.
