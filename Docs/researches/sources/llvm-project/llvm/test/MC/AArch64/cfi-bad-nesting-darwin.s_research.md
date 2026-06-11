# Research: sources/llvm-project/llvm/test/MC/AArch64/cfi-bad-nesting-darwin.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/cfi-bad-nesting-darwin.s`
Purpose: Darwin/Mach-O specific CFI nesting validation. Key symbols are `.cfi_startproc`, `.alt_entry`, and a later global label `_caboose`; integration is Mach-O’s `subsections_via_symbols` rules, and the risk is wrongly rejecting allowed alternate entries or missing forbidden non-private labels between CFI boundaries.
