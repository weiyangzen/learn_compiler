# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_lexical_block_ranges.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_lexical_block_ranges.yaml`
Purpose: negative containment test where a lexical block extends past its parent subprogram. The hierarchy is CU -> subprogram `main` (`0x1000-0x2000`) -> lexical block (`0x1000-0x2001`); integration is parent/child range containment for lexical scopes, and the risk is inclusive/exclusive endpoint handling.
