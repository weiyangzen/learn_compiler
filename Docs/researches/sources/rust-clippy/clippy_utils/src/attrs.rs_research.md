# Research: sources/rust-clippy/clippy_utils/src/attrs.rs

## Purpose

`attrs.rs` provides shared helpers for reading and validating Clippy-specific and rustc attributes.

## Important APIs/Data Structures

- `get_builtin_attr` filters `#[clippy::...]` attributes by name and emits diagnostics for unknown or deprecated built-ins.
- `get_unique_builtin_attr` enforces at most one matching attribute.
- `is_proc_macro`, `is_doc_hidden`, and `has_non_exhaustive_attr` summarize common attribute checks.
- `span_contains_cfg` scans source text for a `#[cfg(...)]` sequence.
- `LimitStack` tracks nested numeric attribute limits such as cognitive complexity.

## Control Flow

Attribute extraction iterates over attribute paths, validates the `clippy` tool prefix, handles the deprecated `cyclomatic_complexity` spelling, and returns only matching built-in names. `LimitStack` pushes and pops parsed `u64` values while traversing nested scopes. `span_contains_cfg` tokenizes source text and searches for the token sequence `# [ cfg`.

## Dependencies

The file depends on rustc attribute traits, session diagnostics, HIR attribute lookup, tokenization helpers, `TyCtxt`, ADT definitions, and local source-range utilities.

## Integration Points

Clippy lint passes use these helpers to honor `#[clippy::msrv]`, `#[clippy::cognitive_complexity]`, third-party Clippy attributes, proc-macro attributes, documentation visibility, and non-exhaustive type metadata.

## Risks

Attribute spelling and allowed-name policy are centralized here; missing an allowed name can produce hard errors. `LimitStack` relies on balanced push/pop traversal and debug asserts on mismatch. Source-token scanning for `cfg` is heuristic and depends on source availability.

## Test/Build Signals

Tests should cover valid, duplicate, unknown, deprecated, numeric, and malformed Clippy attributes; non-exhaustive ADTs and fields; and spans containing `cfg` across whitespace/comments.
