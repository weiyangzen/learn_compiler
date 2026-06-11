# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fclamp.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fclamp.s`
Positive MC coverage for `fclamp` across `.d`, `.h`, and `.s` element widths and across 2-register and 4-register grouped destinations. It verifies canonical explicit-list printing, raw encodings, missing-SME2 rejection, and decode fallback. The main dependency is only `+sme2`; no extra subtype feature is required in this visible subset. Study note: this file broadens the SME2 test surface beyond ZA updates, showing grouped-Z arithmetic/transform instructions with mixed scalar inputs.
