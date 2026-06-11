# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/dump_dwo.dwo.yaml

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/Inputs/dump_dwo.dwo.yaml`
- Purpose/role: Hand-authored split-DWARF `.dwo` ELF fixture.
- Key content: Supplies `.debug_info.dwo`, `.debug_abbrev.dwo`, `.debug_str.dwo`, and `.debug_str_offsets.dwo` with a compact CU containing subprograms/parameters/base types and DWO-specific sections marked `SHF_EXCLUDE`.
- Risks/study notes: Useful baseline for `llvm-dwarfdump` DWO-path handling and for understanding raw DWO section composition without a corresponding skeleton CU shown here.
