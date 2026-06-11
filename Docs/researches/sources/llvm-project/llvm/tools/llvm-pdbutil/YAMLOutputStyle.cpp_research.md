# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/YAMLOutputStyle.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/YAMLOutputStyle.cpp`
Implements PDB-to-YAML serialization for multiple native streams and module contents. `dump()` orchestrates optional sections based on `opts::pdb2yaml::*`, `dumpDbiStream()` serializes module info/files/subsections/symbols plus section headers, and TPI/IPI/publics are converted through `CodeViewYAML` adapters. Dependencies are native PDB readers, YAML model types in `PdbYaml.h`, and CodeView subsection/symbol converters; risks are high memory/output volume for full dumps, repeated string-table loading in DBI module processing, and “best effort” behavior only for some optional streams.
