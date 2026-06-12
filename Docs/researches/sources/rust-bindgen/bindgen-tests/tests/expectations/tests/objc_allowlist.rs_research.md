# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/tests/objc_allowlist.rs

## Purpose

This expectation validates Objective-C allowlisting on macOS. It emits the selected Objective-C class wrapper, protocol traits, category trait, and message-send methods while omitting unrelated Objective-C items.

## Important APIs and Data Structures

Structs include `AllowlistMe`. Type aliases include `id`. Extern functions include `alloc`. Traits include `PSomeProtocol`, `IAllowlistMe`, `AllowlistMe_InterestingCategory`. Representation attributes observed: `transparent`. Derive sets include `Debug, Copy, Clone`.  

## Control Flow

Runtime behavior is local to generated helper methods and compile-time layout checks; no `extern "C"` block is emitted in this snapshot. Unsafe helper methods operate on raw pointers or packed storage but do not call foreign code.

## Dependencies

It depends on Rust compiler support for bindgen-generated attributes and lint allowances. Objective-C output depends on the `objc` crate macros and the macOS Objective-C runtime.

## Integration Points

The file integrates with the bindgen expectation-test harness as a golden Rust snapshot. The whole binding is gated to macOS with `cfg(target_os = "macos")`.

## Risks

Objective-C selectors and class names are runtime-resolved and can fail outside the expected macOS runtime environment.

## Test and Build Signals

A passing signal is that this exact generated Rust snapshot remains accepted by the bindgen test harness.
