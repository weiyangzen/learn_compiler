# Research: sources/sparse/sparse-llvm.c

## Purpose
`sparse-llvm.c` is an example LLVM bitcode backend for Sparse. It parses and linearizes C symbols, maps Sparse types and instructions to LLVM C API objects, verifies the module, and writes bitcode to stdout.

## Important APIs/Data Structures
`struct function` carries the LLVM builder, current function, and module. Type conversion centers on `symbol_type()` and helpers for functions, arrays, structs, unions, pointers, and base types. Value conversion uses `pseudo_to_value()`, `get_operand()`, `get_ioperand()`, `adjust_type()`, and `calc_memop_addr()`. Instruction output is dispatched through `output_insn()` and specialized `output_op_*()` functions.

## Control Flow
`main()` initializes Sparse, creates an LLVM module, sets target metadata, compiles initial symbols, then compiles each source file from the file list. `compile()` expands symbols, emits prototypes, linearizes functions into entrypoints, or emits global data. `output_fn()` creates LLVM basic blocks, emits instructions in block order, then completes phi incoming edges. `output_data()` handles basic global initializers.

## Dependencies
The file depends on LLVM C headers for Core, BitWriter, Analysis, and Target APIs. It also depends on Sparse `symbol.h`, `expression.h`, `linearize.h`, and `flow.h`.

## Integration Points
The shell wrappers `sparsec`, `sparsei`, and `sparse-llvm-dis` consume this backend. It uses Sparse global target settings such as `bits_in_pointer` and `arch_m64`, and calls `report_stats()` after module disposal.

## Risks
This backend is incomplete: several opcodes assert, inline asm is unsupported, unions are opaque byte arrays, struct member count is capped at 64, and only selected target layouts are set. LLVM API version branches must stay correct for LLVM 14 versus newer opaque pointer APIs. Type caching uses `sym->aux`, so recursive and reused type state must be handled carefully.

## Test/Build Signals
Build requires LLVM C development headers and `llvm-config` metadata. Runtime signals include LLVM verifier output, successful bitcode writing, wrapper execution through `llc`, `lli`, and `llvm-dis`, and tests for function calls, phis, branches, globals, string literals, casts, loads, and stores.
