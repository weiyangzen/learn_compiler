# Research: sources/perfetto/src/trace_processor/core/tree/tree_transformer.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/tree_transformer.h`
Purpose: declaration of the tree transformation pipeline. Exposes `ResolveColumn`, `column_type`, `FilterTree`, `PropagateDown`, and rvalue-only `ToDataframe()`, plus internal bookkeeping structs `RegInit` and `PropagateInfo`.

Dependencies: dataframe specs/dataframe, tree columns/specs, `OwnedSqlValue`, `StorageType`, `StringPool`, and a forward declaration of `BytecodeBuilder`. Integration role: public façade for tree transformations, hiding the bytecode compilation details from callers. Risks: mutable internal accumulation means one instance is effectively a single-use plan builder/executor; later filters can reference propagated columns only because `PropagateDown` mutates `cols_`. Study notes: comments explicitly document the reparenting semantics for filtered-out nodes and the lifetime requirement for string/blob filter values.
