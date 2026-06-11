# Research: sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/symbol-offset.yaml

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-pdbutil/Inputs/symbol-offset.yaml`
Large DBI symbol-stream fixture for procedure/local symbol offset handling, especially nested `S_INLINESITE` scopes. Key records are `S_GPROC32`, `S_FRAMEPROC`, multiple `S_LOCAL`/`S_DEFRANGE_FRAMEPOINTER_REL` pairs, nested inline sites, and `PtrParent`/`PtrEnd` offsets tying scope structure together. It supports tests that reconstruct symbol ranges and nesting; the main risk is fragility from manually maintained byte offsets and inline-scope boundaries.
