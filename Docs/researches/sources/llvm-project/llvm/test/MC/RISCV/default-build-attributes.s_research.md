# Research: sources/llvm-project/llvm/test/MC/RISCV/default-build-attributes.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/default-build-attributes.s`
- Purpose: checks default ELF build attributes emitted by `llvm-mc -riscv-add-build-attributes`.
- Important symbols/config: verifies attribute 5 strings like `rv32i2p1`, `rv64i2p1`, and with `-mattr=+m` the expanded `..._m2p0_zmmul1p0`; also asserts attribute 4 is absent.
- Dependencies/integration: ties target feature selection to assembler-emitted `.attribute` metadata.
- Risks/study notes: the test shows LLVM models `+m` as also implying `zmmul` in attribute strings. It is about metadata emission, not instruction acceptance.
