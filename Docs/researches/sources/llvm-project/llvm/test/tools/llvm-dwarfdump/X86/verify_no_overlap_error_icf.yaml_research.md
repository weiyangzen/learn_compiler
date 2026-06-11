# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_no_overlap_error_icf.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_no_overlap_error_icf.yaml`
Purpose: regression around overlap rules: identical function ranges are allowed, overlapping `DW_AT_ranges` on distinct subprograms are allowed in some scenarios, but modified non-identical overlaps should fail. Key configuration is `split-file`-driven multi-run mutation, range lists at offsets `0x0/0x50/0xA0`, direct-range subprograms `foo1/foo2/foo3`, range-based subprograms, and a lexical block with intentionally duplicated ranges; integration is verifier overlap policy, and the study point is the nuanced distinction between valid identical overlap and invalid partial overlap.
