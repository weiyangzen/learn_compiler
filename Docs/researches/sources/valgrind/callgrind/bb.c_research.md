# Research: sources/valgrind/callgrind/bb.c

## Purpose
This module manages Callgrind `BB` records, the per-tool hash table that remembers translated basic blocks by object and file offset.

## Important APIs/Data Structures
It owns static `bb_hash bbs`. Public APIs are `CLG_(init_bb_hash)`, `CLG_(get_bb_hash)`, `CLG_(get_bb)`, and `CLG_(delete_bb)`. Internal helpers include `bb_hash_idx`, `resize_bb_table`, `new_bb`, `lookup_bb`, and `obj_of_address`.

## Control Flow
Initialization allocates a hash table. `CLG_(get_bb)` resolves an address to an `obj_node`, looks up the object-offset key, asks instrumentation support for instruction/jump counts, reuses an existing `BB` or creates one, and attaches function debug info. `CLG_(delete_bb)` unlinks a BB by address and frees it only if no BBCCs reference it.

## Dependencies
It depends on `global.h`, Valgrind debug-info APIs, `CLG_(collectBlockInfo)`, `CLG_(get_obj_node)`, and `CLG_(get_fn_node)`.

## Integration Points
Instrumentation calls `CLG_(get_bb)` as translations are generated. BBCC setup and dump logic later depend on the `BB` instruction metadata, jump metadata, object, function, and line fields.

## Risks
The key relies on object identity plus offset, and `obj_of_address` updates mapping offsets when shared objects are remapped. Retranslation mismatches assert if instruction counts differ. Deleting a BB with live BBCCs intentionally leaves it allocated.

## Test/Build Signals
Stable Callgrind runs across translation-cache eviction and shared-object remapping validate this code. Debug messages and statistics such as `bb_hash_resizes` and `bb_retranslations` are useful signals.
