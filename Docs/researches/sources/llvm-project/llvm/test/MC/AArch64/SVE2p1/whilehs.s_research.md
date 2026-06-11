# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehs.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilehs.s`
Positive MC regression for `whilehs`: the RUN matrix drives `llvm-mc`/`llvm-objdump` under `+sme2` and `+sve2p1`, plus feature-disabled failure and encode-disassemble-roundtrip checks via `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, and `CHECK-UNKNOWN`. It covers PN forms and paired-predicate list forms over `.b/.h/.s/.d`, `vlx2`/`vlx4`, and `xzr`; this file anchors opcode bits, printer spelling, and unknown-decoding fallback, but only for sampled operands.
