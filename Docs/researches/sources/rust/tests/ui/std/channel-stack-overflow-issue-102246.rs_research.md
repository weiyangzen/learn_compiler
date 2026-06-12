# Research: sources/rust/tests/ui/std/channel-stack-overflow-issue-102246.rs

## Purpose

`sources/rust/tests/ui/std/channel-stack-overflow-issue-102246.rs` is a Rust UI-test source file for standard library behavior. It acts as a run-pass execution test, directives: run-pass, needs-threads, compile-flags: -Copt-level=0, source note: The channel's `Block::new` was causing a stack overflow because it held 32 item slots, which is 1MiB for this test's `BigStruct` -- instantiated on the stack before moving to `Box::new`., key declarations include const N, struct BigStruct, fn main and keeps the compiler behavior around `channel-stack-overflow-issue-102246.rs` pinned to this small fixture rather than to a larger crate.

## Important APIs and Data Structures

- Struct declarations: `BigStruct`
- Const declarations: `N`, `SLOTS`, `STACK_SIZE`
- Fn declarations: `main`
- Imported or linked items: `use std::sync::mpsc::channel`, `use std::thread::Builder`
- Exercised APIs and mechanisms: threading API.

## Control Flow

Execution enters `main`, which drives the assertions, diagnostic-triggering expressions, or compile-time constructs in the test. Loops or iterator adapters provide repeated execution/type-checking of the same rule over several values.

## Dependencies

- Source-level dependencies: `use std::sync::mpsc::channel`, `use std::thread::Builder`

## Integration Points

- Located under `tests/ui/std`, so it is consumed by rustc compiletest as part of the UI suite for standard library behavior.
- Passing behavior is validated by compiletest through the directive-selected mode rather than by external unit-test discovery.

## Risks

- Threading behavior is timing- and scheduler-sensitive, so the test should avoid depending on precise wakeup order beyond the asserted contract.

## Test and Build Signals

- Compiletest directives: run-pass, needs-threads, compile-flags: -Copt-level=0
- Expected mode: run-pass execution test.
- Runtime signal comes from successful execution of `main` and its `assert!` or `assert_eq!` checks.
- Custom compile flags are part of the test surface and should be preserved when moving or minimizing the file.
