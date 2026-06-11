# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/andqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/andqv.s`
Positive encoding test for `andqv` over `.16b/.8h/.4s/.2d`. It verifies exact bytes, `+sve2p1`/`+sme2p1` support, object disassembly, unknown decoding without those features, and re-assembly from raw bytes.

Integration role: MC encoding-table regression test for bitwise reduction. Study note: compare with `addqv.s` and `eorqv.s` to isolate opcode-field changes while operand grammar stays constant.
