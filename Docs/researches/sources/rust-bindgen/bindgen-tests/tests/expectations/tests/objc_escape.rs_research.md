# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/objc_escape.rs

## Purpose

Objective-C name escaping: classes and methods whose source names collide with Rust or generated identifiers are emitted as usable Rust wrappers. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes structs: `A`, `B`; traits: `IA`, `IB`; type aliases: `id`; public functions/methods: `alloc`; representation attributes: `repr(transparent)`.

## Control Flow

Objective-C wrapper constructors call `msg_send!(class!(...), alloc)`, while trait methods dispatch selectors through `msg_send!` on the dereferenced receiver or class object.

## Dependencies

the `objc` crate macros/runtime (`msg_send!`, `class!`, `sel!`, `objc::runtime::Object`); `std::os::raw` C integer and character aliases.

## Integration Points

Consumes Objective-C runtime/class metadata through the `objc` crate and is gated for macOS where Objective-C tests are meaningful.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime. Objective-C selector or receiver mismatches can compile yet fail dynamically because message dispatch is late-bound.

## Test/Build Signals

The file is macOS-gated with `#![cfg(target_os = "macos")]`, so non-macOS builds should skip or cfg-filter it. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings.
