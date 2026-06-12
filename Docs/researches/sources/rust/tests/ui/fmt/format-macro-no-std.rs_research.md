# Research: sources/rust/tests/ui/fmt/format-macro-no-std.rs

## Purpose
This UI test targets Rust formatting machinery in `format-macro-no-std`, focusing on format string parsing, argument capture, diagnostics, or trait selection.

## Important APIs and Data Structures
functions: main; attributes: no_std, no_mangle

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; macro expansion is part of the exercised flow

## Dependencies
extern crates std, alloc; imports alloc::string::ToString; core/no_core surface

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fmt/format-macro-no-std.rs`

## Risks
target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
run-pass execution is expected after successful compilation; target/test filters: //@ ignore-emscripten no no_std executables, //@ ignore-wasm different `main` convention

Notable harness directives: //@ run-pass; //@ ignore-emscripten no no_std executables; //@ ignore-wasm different `main` convention
