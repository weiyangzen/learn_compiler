# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/opaque-template-inst-member.rs

## Purpose

Opaque template member emission with `__BindgenOpaqueArray`: containers and inheritance cases carry raw storage for an opaque template instance. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `__BindgenOpaqueArray`, `OpaqueTemplate`, `ContainsOpaqueTemplate`, `InheritsOpaqueTemplate`; representation attributes: `repr(C)`; Several generated `Default` impls use zero-initialization, which is part of the expected bindgen shape for plain layout structs.

## Control Flow

Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI. Default construction allocates uninitialized storage, zero-fills the complete object, and assumes initialization, matching bindgen expectations for C-compatible POD layouts.

## Dependencies

`std::os::raw` C integer and character aliases; `MaybeUninit` and zero-fill default constructors; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime. Opaque storage preserves size but hides invariants; constructing or copying values blindly may violate the original C++ type semantics.

## Test/Build Signals

Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
