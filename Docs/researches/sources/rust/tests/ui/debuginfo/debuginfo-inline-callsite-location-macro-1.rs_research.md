# Research: sources/rust/tests/ui/debuginfo/debuginfo-inline-callsite-location-macro-1.rs

## Purpose
This is a `check-pass` debuginfo stress test for MIR inlining through a macro annotated with `#[collapse_debuginfo(yes)]`. It verifies that thousands of macro-expanded, MIR-inlined calls do not exhaust LLVM inline-callsite discriminator space when macro debuginfo is collapsed.

## Important APIs/Data Structures
The file defines a zero-field `Something` type with `Default`, a `collapsed_macro!` macro that expands to `Something::default()`, `collapsed_debuginfo()`, and `main()`. The macro argument is syntactic stress input; the expansion ignores it.

## Control Flow
`main()` calls `collapsed_debuginfo()`. That function invokes `collapsed_macro!` 4097 times, each producing a default `Something` value whose result is discarded.

## Dependencies
It depends only on Rust's derived `Default` and rustc test directives. Compiler flags enable full debuginfo, disable optimization, and force the MIR `Inline` pass.

## Integration Points
The test exercises rustc debuginfo generation, macro expansion metadata, MIR inlining, and LLVM discriminator emission. It is ignored on MSVC.

## Risks
The main risk is accidental regeneration or refactoring that changes the call count below the discriminator threshold, hiding the regression. Removing `collapse_debuginfo` would change the test's purpose.

## Test/Build Signals
Expected signal is successful compilation with `-Cdebuginfo=2 -Copt-level=0 -Zmir-enable-passes=+Inline` and no debuginfo-related compiler failure.
