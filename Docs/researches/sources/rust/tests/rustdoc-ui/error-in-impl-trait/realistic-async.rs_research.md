# Research: sources/rust/tests/rustdoc-ui/error-in-impl-trait/realistic-async.rs

## Purpose
This source is a rustdoc recovery around impl Trait diagnostics test focused on realistic async. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. The success condition is that rustdoc or rustc accepts the crate without unexpected diagnostics.
Key local themes: `rustdoc`, `async`.

## Important APIs and Data Structures
Primary declared Rust items are `mod windows`, `trait WinFoo`, `fn foo`, `impl WinFoo`, `mod unix`, `trait UnixFoo`, `impl UnixFoo`, `fn bar`.
Attributes shape the test surface: `#[cfg(any(windows, doc))`, `#[cfg(any(unix, doc))`.
Representative first code token: `mod windows {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`mod windows`, `trait WinFoo`, `fn foo`, `impl WinFoo`, `mod unix`, `trait UnixFoo`, `impl UnixFoo`, `fn bar`) create the namespace, type, or diagnostic context under test. The harness validates that command-line options, generated output mode, or pass/fail status matches the directives.

## Dependencies
Rust dependencies/imports visible in the source include `use windows::*;`, `use unix::*;`. It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are type checking, opaque type lowering, diagnostic recovery, and rustdoc item collection.

## Risks
Edition-specific parser behavior can change the expected AST or warning set.

## Test and Build Signals
Compiletest/rustdoc directives include `edition:2018`, `check-pass`. No inline `//~` diagnostic expectations were found in the source. Crate/item attributes observed include `#[cfg(any(windows, doc))`, `#[cfg(any(unix, doc))`. The file has 28 lines, giving a compact UI-test surface for golden-output review.
