# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv/proc-macro-test/imp/src/lib.rs

## Purpose

Defines a suite of simple procedural macros used to test dylib discovery, expansion, panic propagation, token cloning, literal and identifier creation, attribute macros, derive macros, and span APIs.

## Important APIs and Data Structures

Exports function-like macros `fn_like_noop`, `fn_like_panic`, `fn_like_error`, `fn_like_clone_tokens`, `fn_like_mk_literals`, `fn_like_mk_idents`, `fn_like_span_join`, `fn_like_span_ops`, and `fn_like_span_line_column`; attribute macros `attr_noop`, `attr_panic`, `attr_error`; and derives `DeriveReemit`, `DeriveEmpty`, `DerivePanic`, `DeriveError`. Helper functions `clone_stream` and `clone_tree` recursively copy token streams while preserving spans.

## Control Flow

Most macros either return input, panic with a recognizable message, synthesize `compile_error!`, or construct token trees. Span macros call `Span::join`, `Span::def_site`, `resolved_at`, `start`, `line`, and `column`, making server span backends observable in expected test output.

## Dependencies

Depends on unstable `proc_macro_span` and `proc_macro_def_site` features and the compiler `proc_macro` API types `TokenStream`, `TokenTree`, `Group`, `Ident`, `Literal`, `Punct`, and `Span`.

## Integration Points

The built dylib is loaded by `proc-macro-srv::dylib::Expander` and by CLI tests through the server loop. Macro names and kinds form the expected inventory in `list_macros` tests.

## Risks

Because this fixture intentionally uses unstable proc-macro APIs, it requires nightly/bootstrap support. Changes to macro names, ordering, generated token strings, or span behavior will break many expect-test snapshots.

## Test and Build Signals

Signals are successful proc-macro dylib build, expected macro listing, and expansion snapshots in `proc-macro-srv/src/tests/mod.rs` plus CLI panic/missing macro tests.
