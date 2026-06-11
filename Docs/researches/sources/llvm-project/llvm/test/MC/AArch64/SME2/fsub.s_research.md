# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fsub.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fsub.s`
This positive suite covers SME2 `fsub` for both `za.d` and `za.s`, with `vgx2` and `vgx4` lists, shorthand syntax without explicit grouping, and the full encode/disassemble round-trip. `.d` cases require `+sme-f64f64` while `.s` cases require only `+sme2`, so the file doubles as feature-gating coverage. One visible risk is expectation drift in duplicated `CHECK-ERROR` lines; the file is otherwise a straightforward tile-list opcode matrix.
