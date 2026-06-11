# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_str_offsets.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_invalid_str_offsets.yaml`
Purpose: validates `.debug_str_offsets` structural and entry-level verification for both v5 and v4 split-DWO forms. The v5 half exercises invalid string offsets, bad version, bad contribution length modulo entry size, and oversized contribution length; the v4 half checks `.debug_str_offsets.dwo` against `debug_str.dwo`; integration is the dedicated `-debug-str-offsets -verify` path, and the risk is contribution-header parsing/bounds arithmetic.
