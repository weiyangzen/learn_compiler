# Research: sources/rust/compiler/rustc_codegen_cranelift/src/debuginfo/types.rs

## Purpose
This module emits a subset of DWARF type information. It caches type DIEs and supports basic scalar types, empty tuples, arrays, thin pointers/references, tuples, and placeholder array types for unsupported Rust types.

## Important APIs and Data Structures
- `TypeDebugContext` maps `Ty<'tcx>` to gimli `UnitEntryId` to avoid duplicate type DIEs.
- `DebugContext::debug_type` is the public type-lowering entry point.
- `basic_type`, `array_type`, `pointer_type`, `tuple_type`, and `placeholder_for_type` create specific DWARF DIE shapes.
- `return_if_type_created_in_meantime!` prevents recursion races after nested type creation.

## Control Flow
`debug_type` first checks the cache, then dispatches by Rust type kind. Scalars and `()` become `DW_TAG_base_type`. Arrays emit `DW_TAG_array_type` plus a subrange with lower bound and count. Thin pointers emit `DW_TAG_pointer_type` with a pointee reference and name. Tuples emit `DW_TAG_structure_type` with members named `__0`, `__1`, etc., using layout offsets and alignments. Unsupported types lower to a byte-array placeholder sized to the Rust layout.

## Dependencies
The module depends on gimli DIE/attribute APIs, rustc type names, rustc layout queries through `FullyMonomorphizedLayoutCx`, and the root `DebugContext`.

## Integration Points
`debuginfo/mod.rs` uses `debug_type` for function return types and statics. Future variable/argument debug info would also route through this cache. The root context creates `array_size_type`, which `array_type` requires.

## Risks
Type coverage is incomplete. Wide pointers, ADTs, slices, function types, closures, and many other Rust types are placeholders, which limits debugger quality. Placeholder recursion must avoid infinite loops. Array type emission assumes `array_size_type` exists, so it is not suitable in line-tables-only mode.

## Test/Build Signals
Debuginfo tests for scalar variables, arrays, tuples, pointer types, and statics should inspect emitted type DIEs. Debugger display degradation for unsupported types is expected, but malformed DIEs or crashes indicate problems.
