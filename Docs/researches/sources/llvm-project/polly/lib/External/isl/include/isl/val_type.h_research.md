# Research: sources/llvm-project/polly/lib/External/isl/include/isl/val_type.h

## Purpose

`val_type.h` provides opaque type declarations for isl scalar and multi-value objects. It lets other public headers mention `isl_val`, `isl_multi_val`, and value lists without depending on the full arithmetic API in `val.h`.

## Important APIs and Data Structures

- Declares exported opaque `struct isl_val` and typedef `isl_val`.
- Declares exported list type support through `ISL_DECLARE_EXPORTED_LIST_TYPE(val)`.
- Declares exported opaque `struct isl_multi_val` and typedef `isl_multi_val`.

## Control Flow

There is no runtime control flow. The file is a guarded declaration layer with C++ linkage protection.

## Dependencies

It includes `isl/list.h` for list macros and uses isl export annotations. Consumers need `val.h` for actual construction, arithmetic, and serialization APIs.

## Integration Points

This header is included by value users such as `vec.h`, `union_map.h`, affine APIs, and binding generator code. Keeping it small reduces include cycles between scalar, vector, map, and generated multi-object declarations.

## Risks

Changing typedef names or export/list macro usage affects ABI and generated bindings. Since the types are opaque, accidental reliance on struct layout is prevented, but consumers must include the full API before invoking value functions.

## Test and Build Signals

Build checks should confirm that headers including only `val_type.h` can declare pointers and list types in both C and C++. Full isl builds and binding generation validate that the opaque declarations match the definitions used by implementations.
