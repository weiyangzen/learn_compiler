# Research: sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-vcp.yaml

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/Transforms/WholeProgramDevirt/Inputs/import-vcp.yaml`
Purpose: import fixture for pure indirect virtual constant propagation. Important schema: same `VirtualConstProp` payload shape as above, but parent `Kind: Indir`. Integration: validates non-branch-funnel VCP import paths. Risks/study notes: easiest comparison file against `import-vcp-branch-funnel.yaml`.
