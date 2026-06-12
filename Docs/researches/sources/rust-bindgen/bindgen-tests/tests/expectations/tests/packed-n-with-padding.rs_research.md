# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/packed-n-with-padding.rs

## Purpose

Packed struct with padding: `Packed` verifies that bindgen emits explicit padding or layout assertions for packed alignment edge cases. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `Packed`; representation attributes: `repr(C, packed(2))`.

## Control Flow

Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI.

## Dependencies

`std::os::raw` C integer and character aliases; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Packed layouts can make references to fields unsafe or unaligned if downstream code treats them like ordinary Rust fields.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
