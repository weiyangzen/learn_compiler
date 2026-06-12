# Research: sources/llvm-project/polly/lib/External/isl/include/isl/id_type.h

## Purpose
`id_type.h` provides forward declarations and exported typedefs for isl identifier types. It is the lightweight type-only header used where full `id.h` APIs are unnecessary.

## Important APIs/Data Structures
The header declares exported opaque structs `isl_id` and `isl_multi_id` and their typedefs. It also invokes `ISL_DECLARE_EXPORTED_LIST_TYPE(id)` to declare the exported list type for ids without declaring the full list function set.

## Control Flow
There is no runtime control flow in this file. Its compile-time role is to make id-related pointer types visible to other public headers while keeping implementation details hidden and avoiding heavier dependencies.

## Dependencies
The only include is `isl/list.h`, needed for the list type declaration macro. The file also uses the `__isl_export` annotation, which is expected to be available through the broader isl include environment or prior annotation definitions.

## Integration Points
This header is included by `id.h` and by the typed-map headers in this work item. It lets APIs refer to `isl_id *`, `isl_multi_id *`, and id lists without pulling in allocation, hashing, printing, or multi/list function declarations.

## Risks
Because this header is intentionally minimal, consumers that need functions such as `isl_id_copy`, `isl_id_free`, or `isl_id_get_hash` must include `id.h` instead. The declaration of list type macros depends on `isl/list.h`; macro changes there can affect all id-list users.

## Test/Build Signals
Build tests should include this header alone from C and C++ translation units and declare pointers or function signatures using `isl_id`, `isl_multi_id`, and id list types. Downstream compile tests with `id.h` and the id-to-* map headers confirm that this type-only layer remains compatible with full API declarations.
