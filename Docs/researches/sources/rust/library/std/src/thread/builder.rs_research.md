# Research: sources/rust/library/std/src/thread/builder.rs

## Purpose
This file defines `std::thread::Builder`, the configurable thread factory for naming threads, setting stack sizes, disabling spawn hooks, and spawning checked or unchecked lifetime threads.

## Important APIs/Data Structures
`Builder` stores `name: Option<String>`, `stack_size: Option<usize>`, and `no_hooks: bool`. Public methods include `new`, `name`, `stack_size`, unstable `no_hooks`, stable `spawn`, and unsafe stable `spawn_unchecked`.

## Control Flow
Builder methods consume and return `self` for chaining. `spawn()` enforces `Send + 'static` bounds and delegates to unsafe `spawn_unchecked`. `spawn_unchecked()` destructures the builder and calls `lifecycle::spawn_unchecked`, then wraps the resulting `JoinInner` in `JoinHandle`.

## Dependencies
It depends on `JoinHandle`, `lifecycle::spawn_unchecked`, and `crate::io`.

## Integration Points
`thread::spawn()` uses `Builder::new().spawn(...)`. `scoped.rs` implements `Builder::spawn_scoped` in a separate impl block, using the same internal fields.

## Risks
`spawn_unchecked` shifts lifetime safety to the caller. Thread names with interior null bytes panic later when constructing the underlying thread name. `no_hooks` is unstable and changes inheritance behavior for spawn hooks.

## Test/Build Signals
`thread/tests.rs` covers named threads, invalid names, stack-size smoke on Windows, and spawn behavior. Documentation examples also exercise API shape.
