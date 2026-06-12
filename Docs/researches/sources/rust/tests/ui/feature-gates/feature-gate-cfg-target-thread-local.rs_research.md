# Research: sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-thread-local.rs

## Purpose
This UI test verifies that the `thread_local` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
functions: main; statics: FOO; attributes: feature(thread_local), cfg_attr(target_thread_local, thread_local)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; unsafe blocks/items appear where the language feature requires them; inline diagnostic comments identify the intended failure points

## Dependencies
aux-build crates cfg-target-thread-local.rs; extern crates cfg_target_thread_local; foreign ABI blocks C

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-thread-local.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-cfg-target-thread-local.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms; unsafe constructs are intentional test inputs and should not be simplified away

## Test and Build Signals
auxiliary crates: cfg-target-thread-local.rs; target/test filters: //@ ignore-windows FIXME(134939): thread_local + no_mangle doesn't work on Windows; expected diagnostics are encoded inline (2 diagnostic marker(s))

Notable harness directives: //@ ignore-windows FIXME(134939): thread_local + no_mangle doesn't work on Windows; //@ aux-build:cfg-target-thread-local.rs

Feature attributes under test or enabled for setup: thread_local

Representative diagnostic markers: //~^ ERROR `cfg(target_thread_local)` is experimental and subject to change; //~^ ERROR extern static is unsafe
