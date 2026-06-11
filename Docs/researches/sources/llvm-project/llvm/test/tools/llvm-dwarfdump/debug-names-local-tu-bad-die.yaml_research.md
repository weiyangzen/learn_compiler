# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-names-local-tu-bad-die.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/debug-names-local-tu-bad-die.yaml`
Purpose: negative verifier test for `.debug_names` entries that reference a nonexistent DIE in a local type unit. Important components are a real ELF with `.debug_info`, `.debug_abbrev`, `.debug_str_offsets`, `.debug_names`, `.debug_line`, `.debug_line_str`, and `debug_addr`, where the name index entry at `0x7f` points at missing DIE `0x25`; integration is `.debug_names` validation for local type units (`DW_IDX_type_unit` style context), and the risk is resolving DIE references correctly across unit kinds rather than compile units only.
