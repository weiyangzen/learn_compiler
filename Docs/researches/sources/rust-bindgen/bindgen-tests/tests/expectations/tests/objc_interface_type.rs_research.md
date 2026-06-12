# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/objc_interface_type.rs

## Purpose

Objective-C interface types in C declarations: object wrappers, a `FooStruct`, a `kFoo` global, and `fooFunc` exercise typed Objective-C values in normal extern ABI positions. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `Foo`, `FooStruct`; traits: `IFoo`; type aliases: `id`; public functions/methods: `alloc`, `fooFunc`; statics: `kFoo`; representation attributes: `repr(transparent)`, `repr(C)`; Several generated `Default` impls use zero-initialization, which is part of the expected bindgen shape for plain layout structs.

## Control Flow

Objective-C wrapper constructors call `msg_send!(class!(...), alloc)`, while trait methods dispatch selectors through `msg_send!` on the dereferenced receiver or class object. Extern declarations have no Rust body; runtime control transfers directly across the C ABI boundary when callers invoke the generated functions or access statics. Compile-time control flow is dominated by const layout assertions that fail compilation if size, alignment, or field offsets drift from the source ABI. Default construction allocates uninitialized storage, zero-fills the complete object, and assumes initialization, matching bindgen expectations for C-compatible POD layouts.

## Dependencies

the `objc` crate macros/runtime (`msg_send!`, `class!`, `sel!`, `objc::runtime::Object`); `MaybeUninit` and zero-fill default constructors; C ABI extern blocks and exported symbol/link-name attributes; compile-time `size_of`, `align_of`, and `offset_of!` layout checks.

## Integration Points

Consumes Objective-C runtime/class metadata through the `objc` crate and is gated for macOS where Objective-C tests are meaningful. Integrates with the native linker through generated C ABI symbols, including any `link_name` spelling in the snapshot. Feeds bindgen expectation tests that compare generated Rust layout, accessor names, and assertion constants against this checked-in output.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime. Objective-C selector or receiver mismatches can compile yet fail dynamically because message dispatch is late-bound.

## Test/Build Signals

The file is macOS-gated with `#![cfg(target_os = "macos")]`, so non-macOS builds should skip or cfg-filter it. Const layout assertions provide immediate compile-fail signals for size, alignment, specialization size, or offset drift. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings. Successful checking requires the generated extern signatures to type-check even though the symbols are not necessarily linked in expectation tests.
