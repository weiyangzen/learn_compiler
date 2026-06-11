# Research: sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-diags-darwin.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-diags-darwin.s`
Purpose: negative Darwin label-arithmetic coverage. It checks parse failure around `@TLVPPAGEOFF` inside parentheses and semantic failures like external subtraction, negative/out-of-range differences, non-private labels breaking subsection reasoning, and cross-section differences; integration is Mach-O-specific fixup classification.
