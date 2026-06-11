# Research: sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-vcp-branch-funnel.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-vcp-branch-funnel.yaml`
Purpose: import fixture mixing `BranchFunnel` and `VirtualConstProp`. Important schema: each type ID offset has `Kind: BranchFunnel` and `ResByArg` entries with `Kind: VirtualConstProp`, plus `Info`, `Byte`, and `Bit`. Integration: tests combined branch-funnel and virtual constant propagation encoding. Risks/study notes: byte/bit fields are the key schema detail here.
