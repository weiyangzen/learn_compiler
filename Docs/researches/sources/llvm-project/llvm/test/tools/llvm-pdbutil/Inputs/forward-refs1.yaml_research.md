# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/forward-refs1.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/forward-refs1.yaml`
YAML CodeView TPI stream fixture describing a forward-reference struct `Foo` and its later full definition. Key records are `LF_STRUCTURE` with `ForwardReference`, `LF_POINTER`, `LF_MFUNCTION`, `LF_FIELDLIST`, and the final non-forward `LF_STRUCTURE` sharing the same unique name `.?AUFoo@@`. It integrates with `yaml2obj`/PDB tooling tests for forward-ref resolution; risk is manual type-index consistency (`4096+`) across records.
