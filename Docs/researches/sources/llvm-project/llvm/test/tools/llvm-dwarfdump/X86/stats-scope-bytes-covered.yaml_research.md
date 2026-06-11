# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/stats-scope-bytes-covered.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/stats-scope-bytes-covered.yaml`
Purpose: verifies that statistics distinguish “bytes in any scope covered by location” from “bytes in parent scope covered by location” for a lexical block with discontiguous ranges. The YAML builds `.debug_loc` and `.debug_ranges` plus a v4 DIE tree `CU -> subprogram -> lexical_block -> 2 variables`; it depends on `yaml2obj` and the statistics codepath, and the study point is interval intersection between parent ranges and wider/narrower variable locations.
