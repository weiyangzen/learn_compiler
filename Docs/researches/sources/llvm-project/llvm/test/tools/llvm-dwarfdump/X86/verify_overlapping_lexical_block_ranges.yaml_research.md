# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_overlapping_lexical_block_ranges.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_overlapping_lexical_block_ranges.yaml`
Purpose: negative test for overlapping sibling lexical blocks inside one subprogram. The structure is CU -> `main` (`0x1000-0x2000`) -> block `[0x1100,0x1300)` and block `[0x12FF,0x1300)`; integration is sibling-range overlap checks for lexical scopes, and the risk is off-by-one boundary treatment near `0x12FF/0x1300`.
