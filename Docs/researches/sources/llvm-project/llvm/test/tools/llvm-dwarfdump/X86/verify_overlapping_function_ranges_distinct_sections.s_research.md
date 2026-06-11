# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_overlapping_function_ranges_distinct_sections.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_overlapping_function_ranges_distinct_sections.s`
Purpose: positive regression that apparently overlapping addresses from different function sections are accepted. The assembly uses `.text.f1` and `.text.f2`, a CU with `DW_AT_ranges`, and two normal subprogram DIEs; integration is verifier handling of relocatable section-relative addresses/ranges, and the study note is that section identity matters, not just numeric offsets.
