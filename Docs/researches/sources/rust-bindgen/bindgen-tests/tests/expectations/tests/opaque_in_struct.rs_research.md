# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/opaque_in_struct.rs

## Purpose

Opaque type embedded in a struct: `container` stores an opaque field while preserving the surrounding C layout contract. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `opaque`, `container`; representation attributes: `repr(C)`, `repr(align(4))`.

## Control Flow

Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI.

## Dependencies

compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Opaque storage preserves size but hides invariants; constructing or copying values blindly may violate the original C++ type semantics.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
