# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_overlapping_function_ranges.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_overlapping_function_ranges.yaml`
Purpose: negative test for two sibling subprogram DIEs with overlapping direct address ranges. The data is small: `main` spans `0x1000-0x2000`, `foo` spans `0x1FFF-0x2000`; integration is overlap detection among sibling functions, and the important detail is that a one-byte overlap must still count as invalid.
