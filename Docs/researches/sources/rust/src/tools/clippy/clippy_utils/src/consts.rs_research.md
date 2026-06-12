# Research: sources/rust/src/tools/clippy/clippy_utils/src/consts.rs

## Purpose
This module implements a lightweight constant evaluator for arbitrary HIR expressions, because rustc's MIR const evaluation is not directly available for every lint expression shape.

## Important APIs/Data Structures
`Constant` represents folded values, including strings, bytes, chars, ints, floats, bools, arrays, tuples, repeats, raw pointers, refs, ADTs, and errors. `ConstantSource` distinguishes local from non-local values. `FullInt` compares signed and unsigned integer values uniformly. `ConstEvalCtxt` stores `TyCtxt`, typing environment, typeck results, source tracking, and syntax context.

## Control Flow
Public constructors build `ConstEvalCtxt` from a `LateContext` or explicit environment. Evaluation flows through `eval`, `eval_local`, `eval_with_source`, `eval_full_int`, and `eval_pat_expr`, which delegate to recursive expression handling. The evaluator folds literals, arrays, tuples, repeats, unary/binary operations, blocks, if expressions, selected const functions, indexing, refs, and struct fields when possible. Public helpers convert literals/MIR constants and expose integer/zero checks.

## Dependencies
The module depends on rustc HIR/type/MIR APIs, rustc_apfloat for f16/f128 parsing, Clippy source/context helpers, and integer clipping/sign-extension utilities.

## Integration Points
Other Clippy utilities and lints use it for safe constant reasoning, including eager/lazy evaluation decisions and `Vec` capacity detection.

## Risks
It is intentionally partial. Unknown expressions return `None`, and syntax-context mismatches mark values non-local. Arithmetic and platform-dependent integer widths require conservative handling.

## Test/Build Signals
Tests should cover literal conversion, arithmetic boundaries, non-local macro contexts, empty collection detection, MIR constant conversion, signed/unsigned `FullInt` ordering, and cases that must refuse evaluation.
