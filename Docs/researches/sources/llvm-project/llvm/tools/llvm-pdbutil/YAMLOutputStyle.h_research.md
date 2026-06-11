# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/YAMLOutputStyle.h

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/YAMLOutputStyle.h`
Declaration for the YAML output backend. It inherits `OutputStyle`, owns a `yaml::Output` and `yaml::PdbObject`, and exposes a single `dump()` entry plus private per-stream helpers. It is selected by the `pdb2yaml` subcommand in the main tool.
