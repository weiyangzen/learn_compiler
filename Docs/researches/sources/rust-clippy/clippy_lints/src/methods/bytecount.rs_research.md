# Research: sources/rust-clippy/clippy_lints/src/methods/bytecount.rs

## Purpose
Detects naive byte counting through iterator filtering, such as `bytes.iter().filter(|b| **b == needle).count()`, and suggests `bytecount::count`.

## Important APIs/Data Structures
The entry point is `check`, which receives the full count expression, the receiver of `filter`, and the filter argument. It uses HIR `Closure`, `ExprKind::Binary`, `PatKind::Binding`, `BinOpKind::Eq`, and type checks for `u8` and slice iterators.

## Control Flow
The check recognizes a single-parameter closure whose body compares the parameter to a `u8` needle. It verifies the filtered receiver is a slice iterator, determines whether the haystack is the original collection or an `.iter()`/`.iter_mut()` receiver, ensures the needle does not use the local parameter, and emits `bytecount::count(haystack, needle)`.

## Dependencies
Uses `clippy_utils` diagnostics, snippets, local-use visitor, reference/block peeling, pattern stripping, diagnostic symbols, and path helpers. Rustc type APIs identify `SliceIter` and `u8`.

## Integration Points
Called from the methods lint dispatcher for `.filter(...).count()` chains under `NAIVE_BYTECOUNT`.

## Risks
The suggested crate may not be a dependency, so applicability is `MaybeIncorrect`. Complex closures, non-equality predicates, or local reuse must not be rewritten.

## Test/Build Signals
Tests should cover `.iter()`, `.iter_mut()`, direct slice iterators, reversed equality operands, reference levels, non-`u8` needles, parameter reuse, and projects without `bytecount` dependency.
