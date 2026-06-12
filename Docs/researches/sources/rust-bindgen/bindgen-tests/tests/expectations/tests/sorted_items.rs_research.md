# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/sorted_items.rs

## Purpose

Sorted item emission: the same core names as `sort-items` are emitted in deterministic sorted order in a flatter snapshot. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `Point`, `Angle`; type aliases: `number`; modules: `root`, `ns`; public functions/methods: `foo`, `bar`, `baz`; constants: `NUMBER`; representation attributes: `repr(C)`.

## Control Flow

Extern declarations have no Rust body; runtime control transfers directly across the C ABI boundary when callers invoke the generated functions or access statics. Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI.

## Dependencies

`std::os::raw` C integer and character aliases; C ABI extern blocks and exported symbol/link-name attributes; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Integrates with the native linker through generated C ABI symbols, including any `link_name` spelling in the snapshot. Integrates with bindgen namespace flattening/module generation; downstream references must use the generated module paths exactly. Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings. Successful checking requires the generated extern signatures to type-check even though the symbols are not necessarily linked in expectation tests.
