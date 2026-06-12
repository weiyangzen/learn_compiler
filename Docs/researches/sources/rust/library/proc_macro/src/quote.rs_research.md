# Research: sources/rust/library/proc_macro/src/quote.rs

## Purpose
This file implements internals for the unstable built-in `proc_macro::quote!` quasiquoter. It turns input token trees into Rust code that constructs a `proc_macro::TokenStream`, including interpolation and repetition support.

## Important APIs/Data Structures
`HasIterator` and `ThereIsNoIteratorInRepetition` are marker types combined with `BitOr` to statically validate repetitions. `RepInterp<T>` wraps interpolated values so repeated metavariable names do not advance iterators multiple times. The `ext` module defines `RepIteratorExt`, `RepToTokensExt`, and `RepAsIteratorExt` to normalize iterator and non-iterator interpolation operands.

## Control Flow
`minimal_quote!` and its helper macros bootstrap token construction without depending on the real `quote!`. `quote(stream)` scans input tokens, tracks whether the previous token was `$`, emits construction code for ordinary tokens, and handles `$ident`, `$$`, and `$( ... ) sep? *` repetition forms. Repetitions collect metavariables recursively, initialize each as an iterator-like value, assert at least one real iterator exists, then generate a `while true` loop that advances variables and appends separators. `quote_span` serializes a span through `save_span` and recovers it in generated code.

## Dependencies
It depends on proc-macro token types from `lib.rs`, the `ToTokens` trait, `BitOr`, and standard collection iterator support for slices, arrays, vectors, and `BTreeSet`.

## Integration Points
`lib.rs` re-exports `quote`, `quote_span`, repetition marker types, and `ext` under the unstable `proc_macro_quote` feature. The compiler loads `quote` in built-in macro registration.

## Risks
The parser is intentionally small and panics on malformed quote syntax. Repetition correctness depends on trait resolution and shadowing behavior in generated code. Hygiene is subtle: generated identifiers and punctuations use `Span::def_site`, while quoted source tokens preserve or recover spans.

## Test/Build Signals
Compile success depends on macro expansion, trait ambiguity avoidance, and feature gates. Practical coverage comes from proc-macro quote tests in the compiler suite; local code also benefits from type-level repetition checks requiring `HasIterator`.
