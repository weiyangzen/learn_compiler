# Research: sources/rust/src/tools/clippy/clippy_lints/src/unit_types/let_unit_value.rs

## Purpose
This helper implements `LET_UNIT_VALUE`, detecting let bindings whose pattern has unit type and suggesting removal or wildcard binding when appropriate.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, format_args, local)`. Key structures are `UnitVariableCollector`, enum `VariableUsage`, and inference helpers `expr_needs_inferred_result`, `each_value_source_needs_inference`, and `needs_inferred_result_ty`.

## Control Flow
The helper skips explicit unit destructuring, macro/async-await spans, direct `()` initializers, and explicit `_: ()` types. If the binding is needed for result-type inference, it suggests a wildcard binding. Otherwise it suggests omitting the let binding and, for named bindings, replaces later variable uses with `()` while handling format-argument captures and field shorthand specially.

## Dependencies
It depends on format macro utilities, source indentation utilities, local assignment/value-source visitors, rustc HIR visitors, typeck pattern types, and diagnostic multipart suggestions.

## Integration Points
`unit_types/mod.rs` calls this helper from `UnitTypes::check_local`, passing shared `FormatArgsStorage`.

## Risks
Suggestions are intricate because removing a unit binding can affect later uses, format captures, field shorthand syntax, and type inference. The code intentionally falls back to wildcard binding when inference may require the local.

## Test/Build Signals
Tests should cover named and wildcard unit bindings, explicit unit types, inferred generic calls, later variable uses, format captures, field shorthand, async-await desugaring, and macro expansions. Build risk is moderate around HIR visitor and format-args APIs.
