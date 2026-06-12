# Research: sources/rust/tests/ui/alloc-error/alloc-error-backtrace.rs

## Purpose
This UI test covers allocation error handling for `alloc-error-backtrace`, including handler signatures, hooks, panic/backtrace behavior, or no_std/global allocator integration. Source comments describe: "We disable tail merging here because it can't preserve debuginfo and thus" "potentially breaks the backtraces. Also, subtle changes can decide whether" Compiletest directives include `run-pass`, `compile-flags:-g -Copt-level=0 -Cllvm-args=-enable-tail-merge=0`, `compile-flags:-Cforce-frame-pointers=yes`, `compile-flags:-Cstrip=none`, `ignore-android FIXME #17520`, `needs-subprocess`, `ignore-fuchsia Backtrace not symbolized, trace different line alignment`.

## Important APIs/Data Structures
- function `fn main()`
- import `use std::alloc::{Layout, handle_alloc_error}`
- import `use std::process::Command`
- import `use std::{env, str}`

## Control Flow
- Execution or compilation reaches `fn main`, which constructs the minimal values or calls needed to expose the tested behavior.
- Important assertion/call sites include `assert!(!output.status.success(), "{:?} is a success", output.status);`; `assert!(stderr.contains("memory allocation of 42 bytes failed"), "{}", stderr);`; `assert!(stderr.contains("alloc_error_backtrace::main"), "{}", stderr);`

## Dependencies
- compiletest directive `compile-flags:-g -Copt-level=0 -Cllvm-args=-enable-tail-merge=0`
- compiletest directive `compile-flags:-Cforce-frame-pointers=yes`
- compiletest directive `compile-flags:-Cstrip=none`
- compiletest directive `ignore-android FIXME #17520`
- compiletest directive `needs-subprocess`
- compiletest directive `ignore-fuchsia Backtrace not symbolized, trace different line alignment`
- compiletest directive `ignore-ios needs the `.dSYM` files to be moved to the device`
- compiletest directive `ignore-tvos needs the `.dSYM` files to be moved to the device`
- compiletest directive `ignore-watchos needs the `.dSYM` files to be moved to the device`
- imports `use std::alloc::{Layout, handle_alloc_error}`
- imports `use std::process::Command`
- imports `use std::{env, str}`

## Integration Points
- Integrates allocator error handling with `#[global_allocator]`, `#[alloc_error_handler]`, panic behavior, and runtime backtrace/hook machinery.
- Compiletest consumes leading directives and inline `//~` annotations as the expected-output contract.

## Risks
- Allocator failure behavior can be platform/runtime dependent; tests must preserve deterministic allocation sizes, panic settings, and environment assumptions.

## Test/Build Signals
- Primary test signals: `run-pass`; `compile-flags:-g -Copt-level=0 -Cllvm-args=-enable-tail-merge=0`; `compile-flags:-Cforce-frame-pointers=yes`; `compile-flags:-Cstrip=none`; `ignore-android FIXME #17520`; `needs-subprocess`; `ignore-fuchsia Backtrace not symbolized, trace different line alignment`; `ignore-ios needs the `.dSYM` files to be moved to the device`; `ignore-tvos needs the `.dSYM` files to be moved to the device`; `ignore-watchos needs the `.dSYM` files to be moved to the device`; `ignore-visionos needs the `.dSYM` files to be moved to the device`; `ignore-windows-gnu`
- A successful run with no assertion failure or unexpected output is the key signal.
- The source has 49 line(s), keeping the regression surface compact and reviewable.
