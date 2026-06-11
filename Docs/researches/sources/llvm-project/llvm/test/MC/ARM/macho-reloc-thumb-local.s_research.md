# Research: sources/llvm-project/llvm/test/MC/ARM/macho-reloc-thumb-local.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/macho-reloc-thumb-local.s`
Purpose: checks a Mach-O data relocation to local Thumb symbols yields the expected odd-address-like encoded value. Important symbols are `_foo`, `_bar`, `_baz`, `.thumb_func`, and data words pointing at those symbols. Integration role is Mach-O treatment of Thumb local symbol addresses/reloctions; study note: the disassembled `.long` content is the observable contract here.
