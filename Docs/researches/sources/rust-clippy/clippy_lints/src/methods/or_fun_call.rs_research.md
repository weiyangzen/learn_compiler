# Research: sources/rust-clippy/clippy_lints/src/methods/or_fun_call.rs

## Purpose
Detects eager fallback computations inside `or`, `unwrap_or`, `or_insert`, `map_or`, and related methods, and separately detects default-construction patterns that can use `unwrap_or_default` or `or_default`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper paths include `check_unwrap_or_default`, `check_or_fn_call`, and `closure_body_returns_empty_to_string`. `KNOW_TYPES` maps diagnostic receiver types, method names, lambda arity, and lazy suffixes.

## Control Flow
The top-level check scans the fallback argument, including nested expressions where needed. Default-construction detection verifies receiver certainty, MSRV for `Result::unwrap_or_default`, default equivalence, and method availability on the receiver type. Lazy-evaluation detection verifies the receiver is a known `Option`, `Result`, or entry type, the argument can be lazily evaluated, and the argument does not contain `return`.

## Dependencies
Uses eager/lazy analysis, type certainty, default-equivalence helpers, HIR visitors, snippets with syntax context, `VecArgs`, trait implementation checks, and MSRV gates.

## Integration Points
Emits `OR_FUN_CALL` and `UNWRAP_OR_DEFAULT`. It relies on the caller to provide the method name, method span, receiver, arguments, and MSRV.

## Risks
Incorrect laziness suggestions could change evaluation timing or control flow, so the code explicitly rejects arguments containing `return` and only supports known receiver/method combinations.

## Test/Build Signals
Tests should exercise eager function calls, method calls, `map_or` two-argument suggestions, default constructors, vector literal exclusions, and MSRV behavior.
