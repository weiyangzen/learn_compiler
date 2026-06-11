# Research: sources/llvm-project/llvm/tools/llvm-pdbutil/llvm-pdbutil.cpp

Source group: `group-007210-88fd7c996784`
Grouped report: `Docs/researches/groups/group-007210-88fd7c996784_research.md`

## `sources/llvm-project/llvm/tools/llvm-pdbutil/llvm-pdbutil.cpp`
Main driver for `llvm-pdbutil`: defines all subcommands (`dump`, `bytes`, `diadump`, `pretty`, `yaml2pdb`, `pdb2yaml`, `merge`, `explain`, `export`) and their `cl::opt`/`cl::list` flags, then dispatches to helpers like `dumpPretty`, `yamlToPdb`, `pdb2Yaml`, `mergePdbs`, and `exportStream`. Important integration logic includes option implication/normalization (`RawAll`, `pretty::All`, `pdb2yaml::All`), filter propagation into `opts::Filters`, COM initialization, pretty output composition with all dumper classes, YAML-to-PDB reconstruction with native builders, and utility parsing such as `parseRange`/`simplifyChunkList`. Risks/study notes: this file centralizes policy and wiring, so duplicated propagation (`ExcludeTypes` appended twice), option-coupling bugs, and error-path inconsistency can have broad user-visible effects.
