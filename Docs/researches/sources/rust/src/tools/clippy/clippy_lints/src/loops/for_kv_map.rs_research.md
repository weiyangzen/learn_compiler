# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/for_kv_map.rs

## Purpose
This helper implements the `FOR_KV_MAP` loop check, reporting iteration over map key/value pairs when only keys or only values are used. It recommends `.keys()`, `.values()`, or `.values_mut()` as appropriate.

## Important APIs/Data Structures
The helper exposes `check(cx, pat, arg, body, hir_id)`. It analyzes HIR tuple patterns for map iteration, body usage of the key and value bindings, and map iterator receiver types. It emits through the parent `FOR_KV_MAP` lint.

## Control Flow
The check recognizes `for (k, v) in map_like_expr` patterns, determines whether either binding is unused in the loop body, and confirms the loop argument type corresponds to a map iterator/collection where the specialized methods are available. Depending on whether the key or value is unused and whether mutable access is involved, it suggests replacing the loop argument with `.keys()`, `.values()`, or `.values_mut()` and simplifies the loop pattern.

## Dependencies
Dependencies include parent loop lint constants, HIR pattern/body traversal, local binding usage analysis, map type/method recognition through type information, source snippets, and diagnostics with suggestions.

## Integration Points
The file is part of the aggregate `loops` module. It does not register a pass directly; `lib.rs` registers `loops::Loops::new(conf)`, which calls this helper for relevant `for` loops.

## Risks
The lint must distinguish genuinely unused bindings from bindings used through patterns, references, or macro expansions. Suggestions can be wrong if the argument is not a standard map-like type or if pattern destructuring has side effects, so the helper keeps the recognized cases narrow.

## Test/Build Signals
Tests should cover unused key, unused value, mutable value iteration, both bindings used, wildcard patterns, non-map iterators, macro-expanded loops, and suggestion text for borrowed and owned map expressions. Build signals are successful helper integration through the parent loops pass.
