# Research: sources/yasm/libyasm/assocdat.c

## Purpose
`assocdat.c` implements libyasm internal associated-data storage. It lets objects attach arbitrary callback-keyed data blobs and ensures existing data is destroyed when replaced or when the container is destroyed.

## Important APIs/Data Structures
The private `assoc_data_item` stores a `const yasm_assoc_data_callback *callback` and `void *data`. `struct yasm__assoc_data` owns a dynamically resized vector with `size` and `alloc`. Public functions are `yasm__assoc_data_create`, `yasm__assoc_data_get`, `yasm__assoc_data_add`, `yasm__assoc_data_destroy`, and `yasm__assoc_data_print`.

## Control Flow
Creation allocates an initial vector of two items. Lookup linearly scans for the exact callback pointer. Add creates the container on demand, searches for an existing callback entry, grows the vector by doubling when needed, destroys old data if replacing with a different pointer, and stores the new data. Destroy calls each callback's `destroy` hook and frees vector/container memory. Print is currently a TODO.

## Dependencies
It depends on `util.h` allocation helpers, `coretype.h` for callback type definitions, and `assocdat.h`.

## Integration Points
Associated data is an internal extension point for libyasm entities that need module-owned metadata without changing core structs. Callback identity is the key, so modules must keep callback objects stable.

## Risks
The data structure is linear search and suitable only for small counts. `yasm__assoc_data_destroy` assumes every callback has a valid `destroy` function and that data can be passed to it, even when data is NULL. `yasm__assoc_data_print` is unimplemented, limiting debug output.

## Test/Build Signals
Tests should add/get data by callback identity, replace data and verify the old destroy hook runs, add enough entries to force vector growth, pass NULL containers to get/destroy, and destroy containers containing NULL data if callbacks support it.
