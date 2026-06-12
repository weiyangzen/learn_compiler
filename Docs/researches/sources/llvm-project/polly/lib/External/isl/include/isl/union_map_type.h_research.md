# Research: sources/llvm-project/polly/lib/External/isl/include/isl/union_map_type.h

## Purpose

`union_map_type.h` provides forward declarations and list-type declarations for isl union-map and union-set objects. It lets headers refer to `isl_union_map`, `isl_union_set`, and their list containers without including the full operation-heavy APIs.

## Important APIs and Data Structures

- Declares exported opaque `struct isl_union_map` and typedefs it as `isl_union_map`.
- Uses `ISL_DECLARE_LIST_TYPE(union_map)` for union-map list container types.
- Conditionally declares exported opaque `struct isl_union_set`, typedefs `isl_union_set`, and uses `ISL_DECLARE_EXPORTED_LIST_TYPE(union_set)` unless `isl_union_set` is already defined.

## Control Flow

There is no runtime control flow. The preprocessor guard ensures this header can be included repeatedly, while the `#ifndef isl_union_set` guard avoids duplicate union-set declarations in configurations where another header introduced that symbol first.

## Dependencies

The file includes `isl/ctx.h` and `isl/list.h` for context/type annotations and list macros. It uses C++ `extern "C"` guards so C declarations remain link-compatible when included from C++.

## Integration Points

This header is consumed by `union_map.h`, `union_set_type.h`, generated bindings, and any API header that needs only opaque union object handles. It is part of isl's low-cost type-declaration layer, reducing include coupling between set, map, printer, and affine headers.

## Risks

Because it intentionally exposes only opaque declarations, consumers must include the full operation headers before calling functions. Macro ordering matters: duplicate or missing `isl_union_set` guards could break generated list declarations or C++ builds. Changes to export/list macros can affect ABI visibility for container helper functions.

## Test and Build Signals

Build signals are successful C and C++ compilation of headers that include only `union_map_type.h` for pointer declarations, plus successful generated list-type use. ABI/build validation should confirm exported symbols and typedef names stay stable for downstream users.
