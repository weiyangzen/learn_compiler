# Research: sources/rust/src/librustdoc/clean/types/tests.rs

## Purpose

`types/tests.rs` contains unit tests for selected behavior in `clean/types.rs`. The tests focus on how documentation fragments are unindented and combined into an `Attributes::doc_value`, plus one documentation-specific type comparison case for generics.

The file is intentionally small and sits under `#[cfg(test)]` from `types.rs`.

## Important APIs and Data Structures

`create_doc_fragment` constructs a single `DocFragment` from an input string. It uses a dummy span, no item id, interned text, sugared line-doc comment kind, zero indentation, and `from_expansion: false`.

`run_test(input, expected)` is the shared test harness. It creates session globals, builds a doc fragment vector, applies `unindent_doc_fragments`, wraps the result in `Attributes { doc_strings, other_attrs }`, and asserts that `attrs.doc_value()` equals the expected string.

The tested production APIs are `rustc_resolve::rustdoc::unindent_doc_fragments`, `Attributes::doc_value`, and `Type::is_doc_subtype_of`.

The `is_same_generic` test constructs `Type::Generic(sym::character('T'))`, `Type::Primitive(PrimitiveType::Unit)`, and a fresh `Cache`, then checks the asymmetric generic matching rule.

## Control Flow

Each indentation test calls `run_test`. Inside `run_test`, `create_default_session_globals_then` provides the compiler session global state needed for symbols and doc processing. The input fragment is unindented in place, converted into `Attributes`, and compared against the expected doc string.

The indentation cases cover simple shared indentation, multiple paragraphs, preserving extra indentation beyond the base indentation, not ignoring first-line indentation in single-line paragraphs after a blank line, tabs, mixed tab/space indentation, and preserving trailing spaces after indentation removal.

`is_same_generic` also runs inside session globals. It creates a generic type and a unit primitive, then asserts that a generic on the left is not a subtype of a concrete unit, while the concrete unit is a documentation subtype of a generic on the right.

## Dependencies

The tests depend on `rustc_ast::token::{CommentKind, DocFragmentKind}`, `rustc_resolve::rustdoc::unindent_doc_fragments`, `rustc_span::create_default_session_globals_then`, `Symbol`, `DUMMY_SP`, and the parent module imported with `use super::*`.

The type comparison test depends on `crate::clean::types::{PrimitiveType, Type}` and `crate::formats::cache::Cache`.

## Integration Points

These tests validate behavior expected by rustdoc rendering: doc comments should lose common indentation without losing meaningful nested indentation or trailing whitespace, and combined doc values should match downstream markdown input.

The generic subtype test protects a helper used by documentation matching logic, especially where rustdoc needs to compare concrete types against generic placeholders for presentation rather than type checking.

## Risks

The indentation tests depend on `unindent_doc_fragments`, which is outside this file. If that shared rustdoc utility changes, these tests can fail even though `Attributes::doc_value` itself did not change.

The harness uses line-doc sugared fragments with indent zero only. It does not cover block comments, raw `#[doc = "..."]` attributes, fragments from macro expansion, multiple fragments, or nonzero stored indentation.

The subtype test covers only one asymmetric generic case. It does not cover references, aliases, inferred types, tuples, arrays, paths, mutability, or primitive def-id lookup.

## Test and Build Signals

The file itself is test code. Passing signals are the nine doc indentation tests and the `is_same_generic` test under the crate's unit test configuration.

Broader signals should still come from rustdoc integration tests, since these unit tests cover narrow helper behavior and do not exercise full cleaning or rendering.

