# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_instructions.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_instructions.h`
- Purpose: declares the full bytecode instruction set, instruction-cost metadata, and the opcode-indexing machinery.
- Important symbols: instruction structs such as `InitRange`, `AllocateIndices`, `CastFilterValue*`, `SortedFilter*`, `FilterIn*`, `CopyToRowLayout*`, `Distinct`, `SortRowLayout`, `FilterTreeState`, `PropagateTreeDown`; macro lists `PERFETTO_DATAFRAME_BYTECODE_FVF_LIST` and `_STATE_ONLY_LIST`; `BytecodeVariant`; `Index()` overloads.
- Dependencies: heavily tied to common type tags (`StorageType`, ops, nullability), register handle types, and instruction macros.
- Integration role: this is the canonical opcode inventory used by the builder, interpreter dispatch, string parser, and tests. Template type-set ordering directly determines opcode numbering.
- Risks: opcode numbering depends on `BytecodeVariant` order; reordering the macro lists changes ABI/internal encoding. Many `kCost` comments admit current cost constants are heuristic rather than benchmark-backed.
- Study notes: the FVF/state-only split is important because it drives separate dispatch macros in the interpreter implementation.
