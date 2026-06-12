# Research: sources/rust/library/std/src/sys/personality/emcc.rs

## Purpose

This file supplies the required Rust EH personality lang item for Emscripten builds. Emscripten uses C++ exception machinery for Rust panics, so this Rust personality is an aborting placeholder.

## Important APIs/Data Structures

The important item is the `#[lang = "eh_personality"]` function `rust_eh_personality` with the libunwind-style signature.

## Control Flow

If called, `rust_eh_personality` immediately aborts through `core::intrinsics::abort`. Normal Emscripten exception handling is expected to use Emscripten/C++ mechanisms rather than this function.

## Dependencies

The file depends on the `unwind` crate ABI types and `crate::ffi::c_int`.

## Integration Points

`sys/personality/mod.rs` selects this module for `target_os = "emscripten"` in non-test builds. It satisfies compiler/lang item requirements.

## Risks

If toolchain behavior changes and this function becomes reachable, any unwinding through it aborts. The comment notes wasm EH would use a different personality.

## Test/Build Signals

Build signals are Emscripten target compilation and lang item satisfaction. Runtime signal is that normal panic/EH paths do not call this function unexpectedly.
