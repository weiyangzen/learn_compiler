# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/tombstone.s

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/tombstone.s`
Purpose: broad regression test for tombstone-address rendering in `.debug_info`, `.debug_ranges`, `.debug_rnglists`, `.debug_addr`, and `.debug_line` for 32-bit and 64-bit cases. Important configuration is two abbrev tables (v4/v5 with `addrx`), four CUs, explicit tombstone values (`0xffffffff`, `0xffffffffffffffff`, plus `debug_ranges` sentinel form), and many rnglist encodings (`start_length`, `start_end`, `base_address`, `base_addressx`, `offset_pair`); it integrates with dump rendering rather than just validation, and the main risk is inconsistent tombstone normalization across section types and address sizes.
