# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/extq-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/extq-diagnostics.s`
Negative test for `extq`. It validates the byte immediate range `[0,15]` and confirms only `.b` element width is legal.

Integration role: parser coverage for a byte-oriented quad extract. Study note: unlike general `ext`, this form is explicitly quad-scoped and byte-only.
