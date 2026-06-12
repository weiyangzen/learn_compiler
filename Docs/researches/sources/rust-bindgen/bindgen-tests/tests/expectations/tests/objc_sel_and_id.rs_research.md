# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/objc_sel_and_id.rs

## Purpose

Objective-C built-in `SEL` and `id` handling: globals and extern function signatures preserve Objective-C selector and object pointer ABI types. This report treats the checked-in Rust as the authoritative artifact for this work item.

## Important APIs/Data Structures

The public surface includes type aliases: `id`; public functions/methods: `f`; statics: `object`, `selector`.

## Control Flow

Extern declarations have no Rust body; runtime control transfers directly across the C ABI boundary when callers invoke the generated functions or access statics.

## Dependencies

the `objc` crate macros/runtime (`msg_send!`, `class!`, `sel!`, `objc::runtime::Object`); C ABI extern blocks and exported symbol/link-name attributes.

## Integration Points

Consumes Objective-C runtime/class metadata through the `objc` crate and is gated for macOS where Objective-C tests are meaningful. Integrates with the native linker through generated C ABI symbols, including any `link_name` spelling in the snapshot.

## Risks

Unsafe blocks and extern items assume the source ABI, object lifetime, and pointer validity are correct; the generated code does not enforce those contracts at runtime.

## Test/Build Signals

The file is macOS-gated with `#![cfg(target_os = "macos")]`, so non-macOS builds should skip or cfg-filter it. Top-level `allow` attributes suppress naming/dead-code warnings expected from generated FFI bindings. Successful checking requires the generated extern signatures to type-check even though the symbols are not necessarily linked in expectation tests.
