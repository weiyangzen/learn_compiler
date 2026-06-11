# Research: sources/llvm-project/llvm/test/TableGen/rc-weight-override.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/rc-weight-override.td`
Purpose: checks register-class weight overrides in generated register-info tables. Dependency is `reg-with-subregs-common.td`; important symbols are `GPR_64_W0`, `GPR_64_W1`, and `GPR_64_W8` with explicit `let Weight`. Risks/study notes: this locks down emitted `RCWeightTable` values and default-vs-override behavior for allocator heuristics.
