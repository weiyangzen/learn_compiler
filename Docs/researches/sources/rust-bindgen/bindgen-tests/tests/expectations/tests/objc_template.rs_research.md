# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/objc_template.rs

## Purpose

Objective-C generic/template spelling: generic Objective-C class wrappers use opaque arrays and distinct traits for single- and multi-generic receivers. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `__BindgenOpaqueArray8`, `Foo`, `FooMultiGeneric`; traits: `IFoo`, `IFooMultiGeneric`; type aliases: `id`; public functions/methods: `alloc`; representation attributes: `repr(C, align(8))`, `repr(transparent)`; Several generated `Default` impls use zero-initialization, which is part of the expected bindgen shape for plain layout structs.

## Control Flow

Objective-C wrapper constructors call `msg_send!(class!(...), alloc)`, while trait methods dispatch selectors through `msg_send!` on the dereferenced receiver or class object. Default construction allocates uninitialized storage, zero-fills the complete object, and assumes initialization, matching bindgen expectations for C-compatible POD layouts.

## Dependencies

the `objc` crate macros/runtime (`msg_send!`, `class!`, `sel!`, `objc::runtime::Object`).

## Integration Points

Consumes Objective-C runtime/class metadata through the `objc` crate and is gated for macOS where Objective-C tests are meaningful.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime. Objective-C selector or receiver mismatches can compile yet fail dynamically because message dispatch is late-bound. Opaque storage preserves size but hides invariants; constructing or copying values blindly may violate the original C++ type semantics.

## Test/Build Signals

The file is macOS-gated with `#![cfg(target_os = "macos")]`, so non-macOS builds should skip or cfg-filter it. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
