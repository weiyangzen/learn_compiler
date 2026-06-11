# Research: sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/obj-hashes-1.yaml

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/PDB/Inputs/obj-hashes-1.yaml`
- Purpose: COFF object fixture for debug type hash stability from a `.debug$T` section.
- Important symbols/config: section `.debug$T` contains pointer/procedure type graph; static section symbol has `SectionDefinition.CheckSum: 2189213922`, `Length: 68`, `Number: 6`.
- Dependencies/integration: ABI-relevant because section checksum and type content influence object-level hash/merge behavior in PDB pipelines.
- Risks/study notes: emitted type order differs from the paired file, so tests likely check hash equivalence despite local index changes.
