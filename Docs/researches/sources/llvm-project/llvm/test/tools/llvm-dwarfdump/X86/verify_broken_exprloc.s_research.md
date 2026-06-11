# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_broken_exprloc.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_broken_exprloc.s`
Purpose: ensures dwarfdump neither crashes on an invalid `DW_FORM_exprloc` byte stream nor misses the verifier error. Key symbols are a tiny `.debug_info` containing `DW_TAG_GNU_call_site_parameter` with one-byte exprloc `0xff`, a matching abbrev, and a minimal `.debug_str`; integration is both decoder rendering (`<decoding error> ff`) and `-verify`, and the risk is expression-parser robustness on malformed opcodes.
