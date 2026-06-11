# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b-sve-only.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1b-sve-only.s`
Purpose: positive tests for `ld1b` forms legal only in SVE, not streaming SME. Important symbols: scalar+vector gather with `uxtw/sxtw`, vector-base forms `[z?.s/#imm]` and `[z?.d/#imm]`, and explicit expectation that `+sme` still errors. Integration role: distinguishes plain SVE gather/load forms from the shared SVE-or-SME subset. Risks/study notes: these tests are architectural-mode guards more than parser-shape tests.
