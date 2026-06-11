# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/PdbYaml.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/PdbYaml.h`
- Declares the YAML-facing data model for synthetic or exported PDB content.
- Important symbols: `yaml::MSFHeaders`, `CoffSectionHeader`, `StreamBlockList`, `NamedStreamMapping`, `PdbInfoStream`, `PdbModiStream`, `PdbDbiModuleInfo`, `PdbDbiStream`, `PdbTpiStream`, `PdbPublicsStream`, and root `PdbObject`.
- Dependencies: raw PDB/MSF/COFF types, CodeView YAML record wrappers, YAML trait macros.
- Integration role: schema layer consumed by YAML mapping code and presumably by YAML import/export modes elsewhere in `llvm-pdbutil`.
- Study note: `PdbObject` stores `StringRef`-heavy substructures alongside a `BumpPtrAllocator &`, so lifetime of parsed YAML strings is allocator-dependent.
