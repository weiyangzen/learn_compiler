# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_core.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_core.h`
- Purpose: defines the compact bytecode record and generic execution-cost model types.
- Important symbols: `Bytecode { uint32_t option; std::array<uint8_t,36> args_buffer; }`, cost tag structs (`FixedCost`, `LogPerRowCost`, `LinearPerRowCost`, `LogLinearPerRowCost`, `PostOperationLinearPerRowCost`), `Cost` variant, `BytecodeVector`.
- Dependencies: only standard headers plus `base::SmallVector`.
- Integration role: every instruction is serialized into a 40-byte-or-smaller trivially-copyable record, which the interpreter switch-dispatches over.
- Risks: `args_buffer` is fixed-size; macro-generated instruction layouts must fit or static assertions fail. The cost model is metadata only here, not enforcement.
- Study notes: the explicit `sizeof(Bytecode) <= 40` constraint is a strong signal that bytecode density matters for cache behavior.
