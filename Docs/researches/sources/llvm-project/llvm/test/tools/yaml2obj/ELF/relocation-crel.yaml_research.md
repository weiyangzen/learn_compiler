# Research: sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-crel.yaml

Source group: `group-007194-b8476e1022dc`
Grouped report: `Docs/researches/groups/group-007194-b8476e1022dc_research.md`

## `sources/llvm-project/llvm/test/tools/yaml2obj/ELF/relocation-crel.yaml`
- Purpose: validates `SHT_CREL` emission and consumer decoding for varied relocation types, symbols, and signed/large addends.
- Study note: the second document captures a max-size accounting edge case for compressed relocation encoding, where conservative headroom for the final SLEB128 byte affects `--max-size` acceptance.
