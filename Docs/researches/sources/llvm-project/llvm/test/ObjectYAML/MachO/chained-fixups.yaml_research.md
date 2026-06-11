# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/chained-fixups.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/chained-fixups.yaml`
Purpose: validate `LC_DYLD_CHAINED_FIXUPS` plus adjacent `LC_DYLD_EXPORTS_TRIE` layout and raw chained-fixups payload dumping. Important configuration is the load-command offset arithmetic, the explicit `ExportTrie` tree, and the raw `ChainedFixups` byte array; integration spans load-command metadata, linkedit blob placement, and export trie coexistence. Risk: this is an offset-sensitive fixture, so command sizes and data-region ordering are the main fragility.
