# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AArch64/DW_AT_APPLE_enum_kind.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/AArch64/DW_AT_APPLE_enum_kind.s`
- Purpose/role: Demonstrates that `llvm-dwarfdump -v` prints `DW_AT_APPLE_enum_kind` and decodes enum-kind values.
- Key content: Tiny Mach-O DWARF assembly with an abbrev for `DW_TAG_enumeration_type` carrying vendor attribute `DW_AT_APPLE_enum_kind`, instantiated twice with values `0` and `1`.
- Risks/study notes: Minimal vendor-extension specimen; useful for attribute/form decoding support.
