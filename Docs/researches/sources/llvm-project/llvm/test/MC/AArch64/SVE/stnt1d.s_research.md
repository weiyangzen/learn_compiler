# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1d.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/stnt1d.s`
Positive encode/decode test for non-temporal doubleword store `stnt1d`, covering bare and braced spellings, VL-scaled offsets, and register-offset form requiring `lsl #3`. It anchors canonical disassembly and encoding bytes for this single-vector non-temporal store.
