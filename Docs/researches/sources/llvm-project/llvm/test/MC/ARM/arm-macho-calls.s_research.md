# Research: sources/llvm-project/llvm/test/MC/ARM/arm-macho-calls.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-macho-calls.s`
- Purpose/config: Mach-O ARM object test for `bl` relocations to a local label and an external symbol.
- Key coverage/integration/risk: verifies the local call uses `ARM_RELOC_BR24 __text` while the external one targets `_elsewhere`; directly relevant to Mach-O relocation selection.
