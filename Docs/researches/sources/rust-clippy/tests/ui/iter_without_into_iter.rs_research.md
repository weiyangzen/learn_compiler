# Research: sources/rust-clippy/tests/ui/iter_without_into_iter.rs

## Purpose
This UI test exercises `clippy::iter_without_into_iter`, `clippy::needless_lifetimes` coverage for iter without into iter scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::iter_without_into_iter, clippy::needless_lifetimes
- Functions: iter, iter_mut, into_iter, main
- Structs: S1, S2, S3, S4, S5, S6, S7, S8, S9, S10
- Impl blocks: S1, S2, S3<'a>, S4, S5, S6, S7<T>, S8<T>
- Macros: generate_impl
- API families used: iterator adapters, numeric casts/arithmetic, synchronization/futures, macros

## Control Flow
- Entry/driver functions include iter_mut, main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.
- Async functions create futures whose captures and yield points are analyzed at compile time.

## Dependencies
- Crate attributes: #![warn(clippy::iter_without_into_iter)]; #![allow(clippy::needless_lifetimes)]
- Compiletest directives: no-rustfix; aux-build:proc_macros.rs
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::iter_without_into_iter, clippy::needless_lifetimes, allowing the harness to run the focused scenario without external setup.
- It also integrates with proc-macro span fixtures referenced directly by the source.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.
- Async desugaring can move captured values across yield points, making Send-ness and lifetime diagnostics sensitive.

## Test/Build Signals
- Source size: 158 lines, 3387 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix; aux-build:proc_macros.rs.
- Lint levels are declared with crate attributes, including #![warn(clippy::iter_without_into_iter)]; #![allow(clippy::needless_lifetimes)].
- Inline comments mark expected behavior, including: Don't lint, there's an existing (wrong) IntoIterator impl; Private type not exported: don't lint.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
