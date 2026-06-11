# Research: sources/llvm-project/llvm/test/MC/MachO/weakdef.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/weakdef.s`
Purpose: verifies `.weak_definition` on coalesced Mach-O sections. Important symbols/configuration: `__ZTS3optIbE` and `__ZTI3optIbE` in coalesced sections, one relocation from RTTI object to type-name symbol, and `WeakDef` symbol flags. Integration role: covers weak-definition metadata on Mach-O `coalesced` sections; risk is losing weak flags or section type `Coalesced`.
