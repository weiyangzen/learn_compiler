# Research: sources/llvm-project/polly/lib/External/isl/include/isl/union_set_type.h

## Purpose

`union_set_type.h` is a minimal compatibility/type header for union sets. It exists so clients can include a union-set type header while reusing the actual `isl_union_set` declaration supplied by `union_map_type.h`.

## Important APIs and Data Structures

- The file does not declare new functions.
- It includes `isl/union_map_type.h`, which provides the `isl_union_set` opaque typedef and exported union-set list type when needed.

## Control Flow

There is no runtime control flow. Include guards prevent repeated inclusion, and the type dependency is delegated entirely to `union_map_type.h`.

## Dependencies

The sole direct dependency is `isl/union_map_type.h`, which in turn depends on isl context and list declaration support.

## Integration Points

Headers that conceptually depend on union-set types can include this file without pulling in full `union_set.h` operations. This keeps type-level includes stable for generated bindings and other isl public headers.

## Risks

The file's correctness depends on `union_map_type.h` continuing to declare `isl_union_set`. Moving that declaration without updating this wrapper would break consumers that rely on `union_set_type.h` alone. Since no APIs are exposed here, misuse usually appears as compile-time incomplete-type or missing-typedef failures.

## Test and Build Signals

Build validation should include C and C++ translation units that include `union_set_type.h` by itself and declare `isl_union_set *` or list-type variables. Generated binding builds are a useful signal that the type-level include graph remains intact.
