# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehi.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehi.s`
Positive test for `whilehi` instruction encodings, feature requirements, object disassembly, and unknown-decoding fallback. Important knobs are `-mattr=+sve2`, `+sme`, and negative disassembly with `-mattr=-sve2`.

Study note: the file demonstrates the same operand matrix as the other `while*` tests, so it is useful for spotting opcode-family regularity across condition variants. Integration role is MC encoding-table regression coverage.
