# Research: sources/perfetto/src/trace_processor/core/interpreter/bytecode_registers.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/interpreter/bytecode_registers.h`
Purpose: defines the typed virtual-register interface used by the bytecode interpreter. `HandleBase`, `RwHandle<T>`, `ReadHandle<T>`, and `WriteHandle<T>` provide index-only typed handles, with static assertions on non-MSVC builds that they remain trivial and `uint32_t`-sized. Core payload types are `Empty`, `StoragePtr`, `NullBitvector`, `StringIdToRankMap`, and the `RegValue` variant that enumerates all currently storable register values.

Dependencies include `StorageType`, `StringPool`, `BitVector`, `Range`, `Slab`, `Span`, and interpreter result types from `interpreter_types.h`. Integration role: this is the ABI-like boundary for instruction implementations and the interpreter runtime; every opcode implicitly depends on the exact variant alternatives and handle typing here. Risks: `RegValue` growth couples many translation units and can become fragile if instruction implementations assume a specific variant layout; `StoragePtr` is raw/untyped beyond the paired `StorageType`, so mismatches are runtime hazards. Study notes: `NullBitvector` is especially important because it unifies dense-null and sparse-null handling by optionally carrying a lazily computed prefix-popcount cache.
