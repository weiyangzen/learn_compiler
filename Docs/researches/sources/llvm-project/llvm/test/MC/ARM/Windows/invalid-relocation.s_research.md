# Research: sources/llvm-project/llvm/test/MC/ARM/Windows/invalid-relocation.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/Windows/invalid-relocation.s`
- Purpose/config: negative Windows incremental-linker-compatible test for `adr r0, invalid_relocation+1`.
- Key coverage/integration/risk: ensures unsupported relocation kinds are diagnosed instead of emitted into COFF, which matters for linker compatibility.
