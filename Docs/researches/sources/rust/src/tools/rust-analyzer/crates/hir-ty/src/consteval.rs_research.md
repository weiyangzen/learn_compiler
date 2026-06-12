# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/consteval.rs

## Purpose

This file implements the high-level constant evaluation interface for `hir-ty`. It creates constant values from literals and paths, converts evaluated allocations back to integer values, evaluates enum discriminants, consts, anonymous consts, and statics through monomorphized MIR, and wraps MIR lowering/evaluation errors.

## Important APIs/Data Structures

- `ConstEvalError` wraps `MirLowerError` and `MirEvalError` and supports pretty printing.
- `intern_const_ref` interns literal values into valtree-backed `Const` values of a known type.
- `literal_ty` computes the default or explicit type for literals.
- `usize_const`, `try_const_usize`, `allocation_as_usize`, `try_const_isize`, and `allocation_as_isize` bridge constants/allocations to target-sized integers.
- `CreateConstError` describes failures while constructing const values from HIR expressions.
- `path_to_const` resolves a value-namespace path to a const/static/const generic parameter.
- `create_anon_const` creates literal, path, inferred, or unevaluated anonymous const values.
- `const_eval_discriminant_variant`, `const_eval`, `anon_const_eval`, and `const_eval_static` are the main evaluation entry points.

## Control Flow

Literal creation first determines target layout, then encodes integer, bool, char, float, string, and byte-string literals as valtrees. Unsupported or mismatched cases produce error consts or `CreateConstError`. Path-to-const resolution asks the resolver for value namespace resolution, accepts consts, statics, and generic const parameters, and rejects functions, locals, type constructors, and enum variants as const values.

`create_anon_const` handles simple literals and paths directly. For other expressions, it interns an `AnonConstId` with the owner, expression, expected type, and whether generic parameters may be used, then returns an unevaluated const with identity or empty generic args.

Evaluation entry points use tracked salsa queries. They build monomorphized MIR bodies with appropriate trait environments, call `interpret_mir`, store the resulting allocation, and clone stored errors back to callers. Cycle-result functions convert recursive const evaluation into `MirLowerError::Loop`. Enum discriminant evaluation handles missing discriminants by incrementing the previous value and otherwise evaluates the discriminant MIR, interpreting signedness from `repr`.

## Dependencies

The file depends on `hir_def` IDs, bodies, expressions, literals, resolvers, attr flags, `hir_expand::Lookup`, rustc ABI/float/type IR crates, and many local `hir-ty` components: `HirDatabase`, `Generics`, MIR lowering/eval, next-solver const/allocation/types, display, and stored parameter environments.

## Integration Points

Const evaluation is used by type checking for const generics, enum discriminants, associated consts, statics, diagnostics, and MIR interpretation. `try_const_usize` and `try_const_isize` are integration helpers for layout and const-generic consumers that need concrete scalar values when available.

## Risks

The implementation returns error consts when target data layout is unavailable, which can hide root causes behind later type errors. C string literal interning is still a FIXME. `try_const_usize` and `try_const_isize` only recognize concrete usize/isize valtrees or successfully evaluated unevaluated consts. Evaluation depends on monomorphized MIR and trait environments being correct; wrong substitutions or missing trait envs can produce incorrect allocations. Cycle handling reports loops at MIR-lowering level, so diagnostics may be coarse.

## Test/Build Signals

The companion `consteval/tests.rs` and `consteval/tests/intrinsics.rs` exercise this module heavily. Useful signals are `cargo test -p hir-ty consteval`, plus compile checks for MIR, next-solver, and HIR API changes.
