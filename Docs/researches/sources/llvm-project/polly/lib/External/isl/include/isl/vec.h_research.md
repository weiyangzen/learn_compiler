# Research: sources/llvm-project/polly/lib/External/isl/include/isl/vec.h

## Purpose

`vec.h` declares the C API for `isl_vec`, a context-bound vector of isl scalar values. It supports allocation, value access/mutation, comparison, printing, normalization, arithmetic-style transforms, resizing, concatenation, sorting, file input, and element insertion/removal/movement.

## Important APIs and Data Structures

- `struct isl_vec` is opaque and typedefed to `isl_vec`.
- Allocation and lifetime APIs include `isl_vec_alloc`, `isl_vec_zero`, `isl_vec_copy`, and `isl_vec_free`.
- Element APIs include `isl_vec_size`, `isl_vec_get_element_val`, `isl_vec_set_element_si`, `isl_vec_set_element_val`, and whole-vector setters/clearers.
- Transform APIs include `isl_vec_ceil`, `normalize`, `neg`, `add`, `extend`, `zero_extend`, `concat`, and `sort`.
- Layout editing APIs include `drop_els`, `add_els`, `insert_els`, `insert_zero_els`, and `move_els`; IO includes dump, printer output, and file reading.

## Control Flow

Clients allocate a vector in an `isl_ctx`, fill or transform it through consuming `__isl_take` operations, inspect elements as `isl_val` objects, and eventually free it. Size-changing operations return a new managed vector handle, so callers must use the returned pointer after edits.

## Dependencies

The header includes C `stdio.h`, `isl/ctx.h`, `isl/val_type.h`, and `isl/printer.h`. It depends on isl status/size/boolean types and ownership annotations.

## Integration Points

`isl_vec` supports lower-level numeric operations used by matrices, constraints, affine expressions, and parsing/printing internals. It bridges scalar `isl_val` arithmetic with higher-dimensional isl objects and is also useful for diagnostics through printer/dump APIs.

## Risks

Position and size arguments are mostly integer/unsigned values, so out-of-range indices can become implementation errors. Ownership of `isl_val` passed to `set_element_val` is transferred. Operations such as normalize and ceil assume numeric value semantics and can be affected by non-rational or special values if the implementation permits them. Consumers must not retain stale vector pointers after consuming transforms.

## Test and Build Signals

Build signals include successful C/C++ inclusion with value and printer headers. Runtime signals include allocation/free leak checks, element set/get round trips, vector equality/comparison behavior, resize/edit invariants, sorting order, normalization on rational vectors, and file/printer round trips.
