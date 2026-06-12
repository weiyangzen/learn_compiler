# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/iter_kv_map.rs

## Purpose
Detects `HashMap` and `BTreeMap` iterator patterns that destructure key-value pairs only to use keys or values, such as `map.iter().map(|(_, v)| v)`. It recommends dedicated `.keys()`, `.values()`, `.into_keys()`, or `.into_values()` APIs.

## Important APIs/Data Structures
The entry point is `check(cx, map_type, expr, recv, m_arg, msrv, method_name)`. It inspects a closure body, tuple pattern, wildcard side, binding annotation, receiver type, and whether the outer method is `map` or `flat_map`.

## Control Flow
The function first gates `into_iter` suggestions on the MSRV for `into_keys`. It then requires a non-expansion span, a single-parameter closure with a tuple pattern, one wildcard side and one binding side, and a `HashMap` or `BTreeMap` receiver. If the closure body is exactly the kept binding, it replaces the whole chain with keys/values and optional `.flatten()`. Otherwise it rebuilds the remaining mapping over the dedicated key/value iterator.

## Dependencies
Uses `clippy_utils` diagnostics, source snippets, wildcard pattern recognition, MSRV constants, and diagnostic-name checks. HIR closure, body, expression, and pattern nodes drive matching.

## Integration Points
Called from method-chain analysis when a map-like method follows `iter` or `into_iter` on a map. It emits `ITER_KV_MAP`.

## Risks
Suggestions depend on snippets and binding annotations; complex closures may be only partially machine-applicable. MSRV gating prevents suggesting APIs unavailable on older configured toolchains.

## Test/Build Signals
Tests should cover key and value forms, `iter` and `into_iter`, `map` and `flat_map`, typed/ref bindings, non-map receivers, and old MSRV configurations.
