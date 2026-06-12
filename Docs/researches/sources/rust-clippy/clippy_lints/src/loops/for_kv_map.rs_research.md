# Research: sources/rust-clippy/clippy_lints/src/loops/for_kv_map.rs

## Purpose
This file implements `FOR_KV_MAP`, detecting loops over map key-value pairs where one side of the tuple is ignored and suggesting `keys`, `values`, or `values_mut`.

## Important APIs/data structures
The entry point is `check(cx, pat, arg, body, span)`. It inspects two-element tuple patterns and map argument forms including `&map`, `&mut map`, `map.iter()`, and `map.iter_mut()`. It uses pattern wildcard analysis through `pat_is_wild`.

## Control flow
The checker first requires a two-element tuple pattern. It normalizes the loop argument to a map expression and type, accounting for explicit borrowing and iterator methods. If the argument type is a reference to `HashMap` or `BTreeMap`, it determines whether the key or value pattern is unused. It then emits a multipart suggestion that replaces the tuple pattern with the used side and the loop iterable with the matching map method.

## Dependencies
The file uses rustc HIR expression and pattern kinds, type inspection for `ty::Ref`, diagnostic item names for map types, snippet helpers, and span-context walking.

## Integration points
`loops/mod.rs` calls this for all for loops after basic loop-argument checks. Suggestions are made in the loop span context so desugared or macro-influenced spans are handled more carefully.

## Risks
Only `HashMap` and `BTreeMap` diagnostic names are recognized. The lint depends on wildcard analysis to avoid suggesting removal of a pattern that is actually used through bindings. Span recovery can fail in macro contexts, suppressing the lint.

## Test/build signals
Tests should cover keys-only and values-only loops, mutable values, `.iter()` and borrowed forms, non-map tuple iterators, used underscore-like bindings, `HashMap` and `BTreeMap`, and macro span behavior.
