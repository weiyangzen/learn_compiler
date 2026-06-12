# Research: sources/rust-clippy/clippy_lints/src/functions/duplicate_underscore_argument.rs

## Purpose

`duplicate_underscore_argument.rs` implements the early helper for detecting function arguments whose names differ only by a leading underscore.

## Important APIs/Data Structures

The file exposes `check(cx, fn_kind)` for the `EarlyFunctions` pass. It uses an `FxHashMap<String, Span>` of previously seen non-underscore argument names and the AST `FnKind`/`PatKind` API.

## Control Flow

The helper iterates function declaration inputs. For identifier patterns without subpatterns, it records normal names. When it sees `_name`, it looks for a prior `name` and lints at the original argument span if found.

## Dependencies

Dependencies are rustc AST function and pattern nodes, early lint context, `FxHashMap`, and `span_lint` from Clippy diagnostics.

## Integration Points

It is integrated through `functions/mod.rs` as the sole early function lint in this group, because it only needs AST names and does not require type checking.

## Risks

The check is intentionally simple: it ignores non-identifier patterns and only catches the order where the non-underscore argument appears first. It reports the earlier span, which emphasizes the confusing pair but may surprise users expecting the lint on `_name`.

## Test/Build Signals

Tests should cover ordinary pairs, reversed order, multiple arguments, patterns, `_` alone, methods, closures if included by the early function visitor, and macro-expanded signatures.
