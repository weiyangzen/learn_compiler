# Research: sources/sparse/storage.h

## Purpose
`storage.h` defines the public storage model used to keep Sparse pseudos alive across basic blocks.

## Important APIs/Data Structures
`enum storage_type` describes undefined, register, stack, frame, symbol, argument, and bad storage. `struct storage` contains a storage type, display name, users list, and a union for register number, stack offset, or symbol. `struct storage_hash` maps a basic block, pseudo, and `STOR_IN`/`STOR_OUT` direction to storage. Inline allocators create storage objects and register storage hash users.

## Control Flow
There is no top-level executable flow. The inline `alloc_storage()` zero-initializes a storage object. `alloc_storage_hash()` creates a hash entry, sets its storage pointer, and adds that pointer location to the storage's users list so later combining can rewrite all references.

## Dependencies
The header includes `allocate.h` and `lib.h`, and relies on `struct basic_block`, `pseudo_t`, `struct entrypoint`, and `struct symbol` being visible to implementation users.

## Integration Points
`storage.c` implements the declared API. Backends and diagnostics can call `gather_storage()`, `lookup_storage()`, and `show_storage()` to reason about block boundary values.

## Risks
The users list stores pointers to storage pointer fields, not values; misuse can leave dangling entries. The header exposes enough structure for external mutation, so invariants are convention-based.

## Test/Build Signals
Build signals include allocator macro generation and correct type visibility. Runtime signals come from storage setup and verification tests in `storage.c`.
