# Research: sources/llvm-project/polly/lib/External/isl/isl_id_private.h

## Purpose

`isl_id_private.h` defines the private representation of `isl_id` and declares internal id helpers used by isl implementation files.

## Important APIs and Data Structures

- `struct isl_id` contains `ref`, `ctx`, `name`, `user`, cached `hash`, and `free_user`.
- Declares `isl_hash_id()` and `isl_id_cmp()`.
- Declares external static-special object `isl_id_none`.
- Includes templates for `isl_id` lists and multi-id declarations.

## Control Flow

The header has no executable control flow. It supplies the object layout required by `isl_id.c` and other internals that need direct field access.

## Dependencies

It includes public `isl/id.h` and `isl/stream.h`, then relies on `isl_list_templ.h` and `isl_multi_templ.h` macro expansion with `EL isl_id` and `BASE id`.

## Integration Points

The file is used by id allocation, printing/reading, tuple/name handling, and generated containers. The layout supports pointer-based interning and cached hashing shared with hash-map templates.

## Risks

Changing the struct layout or semantics affects every id consumer. The `free_user` callback belongs to the id object, so direct field access by internals must preserve final-free semantics. Template macros must be undefined/redefined consistently around inclusion.

## Test and Build Signals

Build signals include successful compilation of id list and multi-id users. Runtime signals come from `isl_id.c` tests: interned equality, hashing, cleanup callback behavior, and generated list/multi APIs.
