# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvtn-diagnostics.s

Source group: `group-006715-88f45f5605ff`
Grouped report: `Docs/researches/groups/group-006715-88f45f5605ff_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfcvtn-diagnostics.s`
Negative tests for `bfcvtn`, mirroring `bfcvt` by checking 2-register `.s` source lists, aligned starting registers, and `.h` destinations. One visible study note is a likely copy/paste issue in `CHECK-NEXT` (`fcvtn` instead of `bfcvtn`), which does not change the goal but can confuse future maintainers.
