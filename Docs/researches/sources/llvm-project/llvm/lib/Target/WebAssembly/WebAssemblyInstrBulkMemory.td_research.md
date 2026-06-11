# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrBulkMemory.td

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrBulkMemory.td`
- Purpose: TableGen support for wasm bulk-memory instructions and for higher-level memcpy/memset pseudos that preserve LLVM/C semantics and are later expanded with custom inserters.
- Important symbols/configuration:
  - `BULK_I` multiclass applies bulk-memory opcode prefixing (`0xfc00 | lowbyte`) and `HasBulkMemoryOpt` gating.
  - Defines bespoke DAG node types:
    - `wasm_memcpy` with chain/load/store effects
    - `wasm_memset` with chain/store effects
  - `BulkMemoryOps` defines raw wasm instructions:
    - `MEMORY_INIT_A{32,64}`
    - `MEMORY_COPY_A{32,64}`
    - `MEMORY_FILL_A{32,64}`
  - `BulkMemOps` defines codegen-only pseudos:
    - `MEMCPY_A{32,64}`
    - `MEMSET_A{32,64}`
    These use `usesCustomInserter = 1` because lowering introduces control flow.
  - `DATA_DROP` models the raw bulk-memory segment drop.
- Dependencies/integration:
  - Raw instructions map directly to wasm bulk-memory opcodes.
  - Pseudos are consumed by `EmitInstrWithCustomInserter` in `WebAssemblyISelLowering.cpp`, which expands them into CFG triangles around `memory.copy` / `memory.fill`.
- Risks:
  - Distinction between raw wasm instruction semantics and C-library-like `memcpy`/`memset` semantics is critical; confusing them would break zero-length/out-of-bounds behavior.
  - Feature gating on `HasBulkMemoryOpt` means callers must not emit these nodes/pseudos without the proposal enabled.
- Study notes:
  - Address-width specialization is explicit (`I32` vs `I64` register class families), mirroring wasm32/wasm64 pointer modes.
