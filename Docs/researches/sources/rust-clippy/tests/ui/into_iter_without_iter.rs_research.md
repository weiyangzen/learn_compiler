# Research: sources/rust-clippy/tests/ui/into_iter_without_iter.rs

## Purpose
This UI test exercises `clippy::into_iter_without_iter` coverage for into iter without iter scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::into_iter_without_iter
- Functions: into_iter, iter, iter_mut, main, deref, next
- Structs: S1, S2, S3, S4, S5, Issue12037, ImplWithForeignSpan, Allowed, Thing, Thing2
- Impl blocks: IntoIterator for &'a S1, IntoIterator for &'a mut S1, IntoIterator for &'a S2<T>, IntoIterator for &'a mut S2<T>, S3<'a, T>, IntoIterator for &S3<'a, T>, IntoIterator for &mut S3<'a, T>, S4<'a, T>
- Macros: generate_impl
- API families used: iterator adapters, collection APIs, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include iter_mut, main, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::into_iter_without_iter)]
- Imports: std::iter::IntoIterator; std::ops::Deref
- Compiletest directives: no-rustfix: suggestions reference out of scope lifetimes/types; aux-build:proc_macros.rs
- Uses explicit `extern crate` declarations for auxiliary or constrained-runtime setup.

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::into_iter_without_iter, allowing the harness to run the focused scenario without external setup.
- It also integrates with proc-macro span fixtures referenced directly by the source.
- Module declarations such as issue11635, issue12964 define local integration boundaries for item ordering and name resolution.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 227 lines, 5426 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix: suggestions reference out of scope lifetimes/types; aux-build:proc_macros.rs.
- Lint levels are declared with crate attributes, including #![warn(clippy::into_iter_without_iter)].
- Inline comments mark expected behavior, including: Both iter and iter_mut methods exist, don't lint; to fun FPs. Make sure it doesn't happen here (we're using type_of, which should skip the alias).; Fine to lint, the impls comes from a local macro.; A little more involved than the original repro in the issue, but this tests that it correctly.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
