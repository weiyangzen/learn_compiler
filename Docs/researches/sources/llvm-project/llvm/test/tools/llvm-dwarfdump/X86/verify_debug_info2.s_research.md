# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_debug_info2.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_debug_info2.s`
Purpose: crash-resistance test for truncated `.debug_info`. The file contains only a partial CU payload with a nominal length larger than available bytes plus a matching abbrev/string section; integration is defensive unit parsing during `-verify`, and the main risk is bounds checking when reading attributes near the end of the section.
