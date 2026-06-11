# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/export_trie_lc_dyld_info_only.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/export_trie_lc_dyld_info_only.yaml`
Purpose: same export-trie content as the previous file, but routed through `LC_DYLD_INFO_ONLY`’s `export_off`/`export_size` fields. Important configuration is the identical trie tree under `LinkEditData.ExportTrie` and the `llvm-objdump` verification of exported symbols; integration role is proving both Mach-O export mechanisms feed the same structured dumper. Risk: useful for comparing command-model differences while holding trie payload constant.
