# Research: sources/llvm-project/orc-rt/include/orc-rt/SimpleNativeMemoryMap.h

## Purpose
Declares a native OS-backed memory management service for JIT'd code.

## Important APIs/Data Structures
`SimpleNativeMemoryMap` derives from `Service`. Public APIs include `reserve`, `release`, `releaseMultiple`, `initialize`, `deinitialize`, and `deinitializeMultiple`. `InitializeRequest` contains segments with `AllocGroup`, address, size, and content plus `AllocActionPair` finalizers/deallocators. Internal `SlabInfo` tracks slab size and dealloc actions.

## Control Flow
The documented lifecycle reserves address space, initializes segments by copying content/applying permissions/running finalizers, deinitializes by running dealloc actions and resetting permissions, and releases slabs. Multi-release/deinitialize helpers process sequences while retaining last error status.

## Dependencies
Depends on allocation actions, bootstrap, errors, memory flags, service, symbol table, move-only functions, SPS CI interface, maps, mutexes, unordered maps, and vectors.

## Integration Points
Created through `Create` to add service interface symbols to bootstrap info and then owned by `Session`. Uses `AllocAction` contracts and `MemProt`/`AllocGroup` wire representations.

## Risks
Raw addresses must map to known slabs; bad bases produce service errors. Shutdown must deinitialize remaining memory safely while JIT'd code may be winding down. Error aggregation in multi-operation helpers is less expressive by design.

## Test/Build Signals
Runtime tests should reserve/release slabs, initialize permissions/content, run finalizers and dealloc actions, handle bad slab errors, and validate shutdown cleanup.
