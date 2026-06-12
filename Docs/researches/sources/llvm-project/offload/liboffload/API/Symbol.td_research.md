# Research: sources/llvm-project/offload/liboffload/API/Symbol.td

## Purpose
This TableGen file defines the public LLVM Offload symbol API for resolving kernels and global variables from an already-created program.

## Important APIs/Data Structures
`ol_symbol_kind_t` distinguishes `KERNEL` and `GLOBAL_VARIABLE`. `olGetSymbol` looks up a symbol by program, name, and kind and returns an `ol_symbol_handle_t`; the file states that symbol handles are owned by the program. `ol_symbol_info_t` is typed and supports `KIND`, `GLOBAL_VARIABLE_ADDRESS`, and `GLOBAL_VARIABLE_SIZE`. `olGetSymbolInfo` and `olGetSymbolInfoSize` implement the typed query pattern.

## Control Flow
Clients first create/load a program, call `olGetSymbol` with a name and expected kind, and then either launch a kernel elsewhere or query global-variable metadata. The info-size function allows a size query before writing data into user storage.

## Dependencies
The file depends on the shared TableGen API description DSL and generated typed-info machinery. It references program and symbol handle types produced by the broader offload API generation.

## Integration Points
The generated declarations are backed by `olGetSymbol_impl` and symbol-info implementations in `OffloadImpl.cpp`. Kernel symbols feed `olLaunchKernel` and occupancy queries; global variable symbols feed address/size queries used for device global access.

## Risks
The kind passed to `olGetSymbol` is part of lookup identity, so requesting the wrong kind should not be treated as a benign name lookup. Global-variable-only info properties return `OL_ERRC_SYMBOL_KIND` for kernels, which tests should enforce. Program ownership means symbol handles can become invalid when a program is destroyed.

## Test/Build Signals
Build coverage comes through TableGen generation of `OffloadAPI.h` and implementation declarations. Good tests would cover kernel lookup, global lookup, unknown names, info-size queries, wrong-kind info queries, and symbol invalidation after program teardown.
