# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loclists_unused_invalid.s

Source group: `group-006998-4e0b67c5dafa`
Grouped report: `Docs/researches/groups/group-006998-4e0b67c5dafa_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/debug_loclists_unused_invalid.s`
- Purpose/role: regression test that invalid/unused `.debug_loclists.dwo` data does not break dumping of a split-DWARF object when nothing references that section.
- Key points: the file contains a valid skeleton unit, valid `.debug_info.dwo`, string/address tables, pubnames/pubtypes, and a `.debug_loclists.dwo` section with a single invalid byte. This is an important “don’t eagerly parse unrelated bad data” check.
