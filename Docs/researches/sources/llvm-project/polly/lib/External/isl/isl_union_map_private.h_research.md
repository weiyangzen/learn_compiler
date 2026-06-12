# Research: sources/llvm-project/polly/lib/External/isl/isl_union_map_private.h

## Purpose

`isl_union_map_private.h` declares the private representation and internal helper APIs for `isl_union_map` and the union-set aliasing used by isl. It exposes the container shape needed by implementation files while keeping these details outside the public headers.

## Important APIs and Data Structures

- `struct isl_union_map` contains a reference count, a parameter space `isl_space *dim`, and an `isl_hash_table table`.
- Preprocessor aliases map `isl_union_set_list` and `isl_union_set` onto corresponding union-map types before including public union headers.
- Internal lookup and space helpers include `isl_union_set_find_entry()`, `isl_union_map_peek_space()`, and `isl_union_set_peek_space()`.
- Internal predicates and mutators include parameter-space checks, named-parameter validation, `isl_union_map_reset_range_space()`, and `isl_union_map_reset_equal_dim_space()`.

## Control Flow

The header itself has no executable flow. It defines the memory layout expected by source files such as `isl_union_map.c` and allows private callers to inspect the parameter space or find hash entries. Implementations use these declarations after converting union sets to union maps with the established aliasing convention.

## Dependencies

The header includes public `isl/union_map.h` and `isl/union_set.h`, and relies on `isl_space` and `isl_hash_table` definitions being visible through those or transitive private includes in source files.

## Integration Points

This header is the shared private contract for union map/set operations across the isl external library. Files that need efficient lookup or direct space reset behavior include it instead of going through only public APIs.

## Risks

Because it exposes the struct layout, any field change requires synchronized updates to all implementation files that inspect `ref`, `dim`, or `table`. The union-set aliasing macros are order-sensitive and can surprise new includes if they are placed in the wrong context. The reset helpers are private because they assume dimensional compatibility that public callers cannot safely establish.

## Test and Build Signals

Compilation of all files including this header is the main build signal. Runtime signals are indirect: reference counting, union-set conversion, hash lookup, parameter alignment, and private reset operations must continue to behave correctly in the `isl_union_map.c` tests.
