# Research: sources/llvm-project/polly/lib/External/isl/include/isl/obj.h

## Purpose
`obj.h` defines a generic tagged object wrapper and vtable interface for dynamically handling different isl object kinds. It is useful for parser/stream code or generic containers that need copy/add/print/free operations without static type knowledge.

## Important APIs/Data Structures
`struct isl_obj_vtable` contains function pointers for `copy`, `add`, `print`, and `free`. `isl_obj_type` is a pointer to that vtable. The header declares vtables and convenience macros for none, int, val, set, union set, map, union map, pw multi-aff, pw qpolynomial, union pw qpolynomial, pw qpolynomial fold, union fold, and schedule. `struct isl_obj` stores an `isl_obj_type type` and `void *v`.

## Control Flow
Runtime dispatch is table-driven. Generic code inspects or carries an `isl_obj`, then invokes the vtable operation matching the object's type. The header only declares the dispatch table layout and extern vtable instances.

## Dependencies
It includes type headers for sets, maps, union sets/maps, polynomials, and `printer.h`. The vtable print operation returns an owned `isl_printer`.

## Integration Points
`stream.h` returns `struct isl_obj` from `isl_stream_read_obj`, connecting parsing to generic object handling. Printer integration lets generic objects share the regular isl printing pipeline.

## Risks
The `void *` payload has no static type safety; it must match the vtable. Missing or incorrect vtable implementations can cause invalid casts, leaks, or double frees. The add operation may not be meaningful for every object kind and must follow type-specific semantics.

## Test/Build Signals
Tests should parse or construct generic objects of several supported types and exercise copy, add where valid, print, and free. Build signals include successful linkage of all extern vtables declared here.
