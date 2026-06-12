# Research: sources/llvm-project/polly/lib/External/isl/isl_id.c

## Purpose

`isl_id.c` implements interned identifiers for isl. An `isl_id` combines an optional name, optional user pointer, cached hash, reference count, and optional user cleanup callback.

## Important APIs and Data Structures

- Static `isl_id_none` is a special internal id with negative reference count.
- Accessors: `isl_id_get_ctx()`, `isl_id_get_user()`, `isl_id_get_name()`, `isl_id_get_hash()`, and `isl_id_get_free_user()`.
- Allocation/lifetime: `isl_id_alloc()`, private `id_alloc()`, `isl_id_copy()`, `isl_id_free()`, and `isl_id_set_free_user()`.
- Comparison/hash: `isl_id_cmp()`, `isl_hash_id()`, private `isl_id_has_name_and_user()`, and private pointer equality `isl_id_eq()`.
- Text IO: `isl_printer_print_id()`, `isl_stream_read_id()`, and generated read-from-string support.
- Template inclusions generate id lists and multi-id APIs.

## Control Flow

`isl_id_alloc()` computes a hash from the name or user pointer and looks it up in `ctx->id_table`. If an entry already exists for the same name/user pair, it returns a copied reference; otherwise it creates a new id and stores it in the table. Copy increments positive refs and leaves static negative-ref ids unchanged. Free decrements refs, removes the final id from the context hash table, calls `free_user` if present, frees the name, dereferences the context, and releases the object.

Printing emits the name and appends `@<pointer>` when a user pointer is set. Reading consumes one token string and interns it as a name-only id.

## Dependencies

The file includes string support, private context definitions, and `isl_id_private.h`. It depends on the hash table implementation, isl allocation/context refcount helpers, printer/stream/token APIs, and list/multi templates.

## Integration Points

Ids label spaces, tuples, AST bindings, maps, and user-visible symbols throughout isl and Polly. The interning table ensures pointer equality can be used as id equality, which is assumed by generated id-to-* maps.

## Risks

Ids are interned by `(name,user)` identity, so user pointer lifetimes matter. `free_user` runs only when the final reference is freed and should not be changed unexpectedly on shared ids. Pointer printing is not stable across processes. The name-or-user hash path means null names use pointer hashes, while named ids also compare user pointers.

## Test and Build Signals

Tests should cover interning returning pointer-equal ids for equal name/user pairs, refcount copy/free behavior, static `isl_id_none` immunity to free, `free_user` invocation exactly once, print/read name behavior, and generated list/multi id operations.
