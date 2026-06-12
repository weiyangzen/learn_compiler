# Research: sources/rust/compiler/rustc_lint/src/function_cast_as_integer.rs

## Purpose

`function_cast_as_integer.rs` warns when a function item is cast directly to an integer. The lint encourages making the intermediate function pointer cast explicit for readability and correctness.

## Important APIs/Data Structures

The lint is `FUNCTION_CASTS_AS_INTEGER`, implemented by `FunctionCastsAsInteger`. Diagnostics use `FunctionCastsAsIntegerDiag` and `FunctionCastsAsIntegerSugg`. The pass uses `BytePos` to create the lint span between source and target cast expressions.

## Control Flow

`check_expr` matches HIR cast expressions. It reads the final cast type and returns early if the destination is itself a function, function pointer, or raw pointer. It then reads the source expression type; if the source is a function definition item, it emits the lint over the cast target span and suggests inserting an explicit function pointer cast after the function expression.

## Dependencies

The implementation depends on HIR cast expressions, typeck results for the cast expression and source expression, type-kind classification from `rustc_middle::ty`, and typed diagnostics from `crate::lints`.

## Integration Points

The lint is a late pass because it requires type information to distinguish function items from other expressions and to know the final cast target. It emits directly through `tcx.emit_node_span_lint` using the expression HIR id.

## Risks

Span construction assumes the cast syntax shape and uses the source expression high byte plus one byte to start the target span. Unusual formatting or macro expansion can reduce suggestion quality. The destination-type allowlist should be revisited if Rust gains new cast destinations involving function items.

## Test/Build Signals

Tests should cover `foo as usize`, explicit `foo as fn() as usize`, casts to raw pointers, macro-origin casts, methods or associated function items, and formatting variants around `as`.
