# Research: sources/rust-clippy/clippy_utils/src/consts.rs

## Purpose

`consts.rs` implements a lightweight constant-evaluation API for arbitrary HIR expressions. It exists because rustc's MIR const evaluator cannot directly evaluate every expression shape Clippy lints want to inspect.

## Important APIs/Data Structures

- `Constant` represents folded values: strings, bytes, chars, integers, f16/f32/f64/f128, bools, arrays, repeats, tuples, raw pointers, refs, ADT values, and errors.
- `ConstantSource` tracks whether an evaluated value is local or depends on another item.
- `FullInt` compares signed and unsigned integer values consistently.
- `ConstEvalCtxt` holds `TyCtxt`, typing environment, typeck results, source locality, and syntax context.
- Public helpers include `lit_to_mir_constant`, `mir_to_const`, `integer_const`, `is_zero_integer_const`, and `const_item_rhs_to_expr`.

## Control Flow

Callers create `ConstEvalCtxt` from a `LateContext` or explicit environment, then call `eval`, `eval_local`, or `eval_with_source`. The evaluator recursively handles literals, blocks, if expressions, arrays, tuples, references, indexing, unary and binary operations, and selected paths to const items. It falls back to `tcx.const_eval_resolve` for named constants and converts MIR `ConstValue` results back into `Constant`.

## Dependencies

This module depends on rustc HIR, MIR const values, type context, target size information, lexer tokens, `rustc_apfloat` for f16/f128 parsing, Clippy sign-extension helpers, source-span utilities, diagnostic symbols, and `MaybeDef`.

## Integration Points

Many Clippy lints use this evaluator to detect constant integers, zero values, numeric bounds, constant vector capacities, safe eager/lazy rewrites, and literal-derived values without requiring MIR bodies.

## Risks

The evaluator is intentionally partial. Arithmetic must mirror Rust overflow and panic behavior closely to avoid wrong suggestions. Macro/source-context handling marks values non-local when source shape is uncertain. Floating-point NaN and signed-zero behavior is subtle, and rustc const-eval API changes can affect named-constant resolution.

## Test/Build Signals

Tests should cover literal conversion, signed/unsigned bounds, overflow-sensitive operations, division and shift panics, boolean short-circuiting, arrays/repeats/tuples, refs, named constants, macro-context locality, and MIR-to-constant conversions for scalars and float arrays.
