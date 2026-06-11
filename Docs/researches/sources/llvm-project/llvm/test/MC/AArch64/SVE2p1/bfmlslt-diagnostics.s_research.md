# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslt-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslt-diagnostics.s`
Negative test for `bfmlslt`, the long-top counterpart. It enforces lane range, register-class restrictions, and `.s <- .h,.h` width pairing.

Integration role: parser validation for the top-half variant. Study note: paired with `bfmlslb`, it documents the same grammar with a different opcode selection.
