# Research: sources/llvm-project/llvm/test/TableGen/defmclass.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/defmclass.td`
Multiclass inheritance/field-override test. `XD`, `XS`, `VEX`, `I`, and multiclasses `R/M/Y` verify that inherited fields like `Prefix` and `hasVEX_4VPrefix` resolve correctly through stacked `defm` composition, and that anonymous `defm` instances do not collide. It targets multiclass composition semantics.
