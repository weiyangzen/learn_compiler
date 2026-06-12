# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/struct_typedef_ns.rs

## Purpose

Namespaced typedefs: generated modules keep struct and enum typedef names distinct across namespaces. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `typedef_struct`; enums: `typedef_enum`; modules: `root`, `whatever`, `_bindgen_mod_id_12`; representation attributes: `repr(C)`, `repr(u32)`.

## Control Flow

Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI.

## Dependencies

`std::os::raw` C integer and character aliases; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Integrates with bindgen namespace flattening/module generation; downstream references must use the generated module paths exactly. Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Enum representation and discriminant choices must remain stable across compiler targets and source-header changes.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
