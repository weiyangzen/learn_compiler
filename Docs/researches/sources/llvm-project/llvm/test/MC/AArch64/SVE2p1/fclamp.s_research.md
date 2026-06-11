# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fclamp.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fclamp.s`
Positive encoding/feature test for `fclamp` in `.h/.s/.d` forms, including legal `movprfx`. It requires `+sve2p1` or `+sme2`, checks exact bytes, unknown decoding, and re-disassembly.

Integration role: encoding-table coverage for FP clamp across widths. Study note: the presence of both SVE2p1 and SME2 gating is a recurring pattern for many new arithmetic forms.
