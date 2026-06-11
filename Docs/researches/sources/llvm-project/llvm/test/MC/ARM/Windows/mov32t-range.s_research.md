# Research: sources/llvm-project/llvm/test/MC/ARM/Windows/mov32t-range.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/Windows/mov32t-range.s`
- Purpose/config: Windows Itanium COFF test for `movw`/`movt` against a far `.rdata` symbol after a 64 KiB buffer.
- Key coverage/integration/risk: verifies emission of a single `IMAGE_REL_ARM_MOV32T` relocation on the `movw` half plus correct encoded high-half value in `movt`; protects paired-relocation lowering and addend folding.
