# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/addqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/addqv.s`
Positive test for `addqv` across `v*.16b/.8h/.4s/.2d`, predicates `p0..p7`, and `z` source widths. It validates `+sve2p1` and `+sme2p1`, exact encoding bytes, unknown decoding without those features, and re-disassembly from raw encoding.

Study note: this file documents the instruction’s mixed register model clearly: result in `v`, mask in restricted `p`, source in `z`. Integration role: MC encoding and extension-gating coverage.
