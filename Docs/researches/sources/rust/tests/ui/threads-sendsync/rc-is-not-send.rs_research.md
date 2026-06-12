# Research: sources/rust/tests/ui/threads-sendsync/rc-is-not-send.rs

## Purpose
Test that `Rc<T>` cannot be sent between threads. The file is a negative diagnostic coverage case for threading and Send/Sync, centered on `rc-is-not-send` and thread spawning, channels, auto-trait checking, and TLS interactions.

## Important APIs/Data Structures
- declared items include `struct Port`, `struct Foo`, `impl Drop`, `fn drop`, `fn foo`, `fn main`.
- notable attributes: `#[derive(Debug)]`.
- imports/crates: `use std::rc::Rc;`, `use std::thread;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic thread spawning/joining or channel operations create the concurrency path under test expected-error annotations pin 1 compiler error site(s).

## Dependencies
- source imports/crates: `use std::rc::Rc;`; `use std::thread;`.

## Integration Points
- This report should be read as a leaf UI test tied to thread spawning, channels, auto-trait checking, and TLS interactions. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with `std::thread`, channels, auto traits, unwind handling, and the compiler checks that enforce `Send`/`Sync` across thread boundaries.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- scheduler timing and platform threading behavior can make runtime tests flaky if assertions rely on ordering.

## Test/Build Signals
- UI directives/signals: `Test that `Rc<T>` cannot be sent between threads.`.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: `Rc<()>` cannot be sent between threads safely`.
- Source size: 30 line(s); this report was generated from the listed source file only.
