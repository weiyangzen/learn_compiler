# Research: sources/llvm-project/polly/lib/External/isl/include/isl/id.h

## Purpose
`id.h` declares the public API for isl identifiers and multi-identifiers. An `isl_id` binds a name and an opaque user pointer to an isl context and can be used as a stable key in maps and other isl objects.

## Important APIs/Data Structures
The file builds on `isl_id` and `isl_multi_id` opaque types from `id_type.h`. It declares exported list functions for ids, list reading support, and multi-id support through `ISL_DECLARE_MULTI(id)`. Core id APIs include `isl_id_get_ctx`, `isl_id_get_hash`, `isl_id_alloc`, `isl_id_copy`, `isl_id_free`, `isl_id_get_user`, `isl_id_get_name`, `isl_id_set_free_user`, and `isl_id_get_free_user`. Serialization APIs include `isl_id_read_from_str`, `isl_id_to_str`, `isl_printer_print_id`, `isl_id_dump`, plus corresponding multi-id read/print/dump/to-string functions.

## Control Flow
Callers allocate an id with a context, name, and optional user pointer, then pass references through copy/free ownership conventions. If user data needs cleanup, callers attach a free callback with `isl_id_set_free_user`. Hash access enables use as an hmap key. String and printer functions provide input/output paths for both single ids and multi-id collections.

## Dependencies
The header includes `isl/ctx.h`, `isl/id_type.h`, `isl/list.h`, `isl/multi.h`, `isl/printer_type.h`, and `isl/stdint.h`. These dependencies provide context ownership, opaque id declarations, generated list/multi collection APIs, printer type declarations, and the `uint32_t` hash type.

## Integration Points
`isl_id` is the key type for all three typed-map headers in this work item. It also participates in list and multi object generation via isl's declaration macros. The user pointer makes `isl_id` an integration point between isl's symbolic identifiers and client-owned metadata.

## Risks
The user pointer is opaque to isl, so lifetime safety depends on the caller and the optional `free_user` callback. Equality and hashing semantics are not spelled out in this header; consumers should rely on isl APIs rather than assuming name-only identity. Mutating user cleanup policy after ids are shared can create ownership ambiguity if callers are not disciplined.

## Test/Build Signals
Tests should cover id allocation, copy/free reference behavior, name and user retrieval, hash stability, user cleanup callback invocation, parsing/printing round trips, list read support, and multi-id serialization. Build coverage should include typed maps that use `isl_id_get_hash`, id equality, copy, and free operations.
