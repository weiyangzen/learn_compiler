# Research: sources/llvm-project/mlir/include/mlir/IR/PatternBase.td

## Purpose

`PatternBase.td` defines the TableGen base constructs for MLIR declarative rewrite rules (DRR). It provides the `Pattern`/`Pat` classes, native code call wrappers, rewrite directives, and a common value constraint used by ODS/TableGen pattern generation.

## Important APIs/Data Structures

- `addBenefit` is a marker used in the `benefitAdded` DAG.
- `class Pattern<dag source, list<dag> results, list<dag> preds, list<dag> supplemental_results, dag benefitAdded>` models a rewrite rule with a source pattern, result patterns, constraints, supplemental patterns, and benefit delta.
- `class Pat<dag pattern, dag result, ...>` is a single-result shorthand over `Pattern`.
- `NativeCodeCall<string expr, int returns = 1>` wraps C++ expressions for matching, building, or replacement.
- `NativeCodeCallVoid<string expr>` is a zero-result native call wrapper.
- `ConstantLikeMatcher` is a predefined matcher based on `mlir::matchPattern(..., m_Constant(...))`.
- Rewrite directives include `replaceWithValue`, `location`, `returnType`, `either`, and `variadic`.
- `HasNoUseOf` is a `Constraint` requiring `$_self.use_empty()`.

## Control Flow

The file is declarative TableGen input. TableGen consumers read `Pattern` definitions, bind symbols in source DAGs, apply constraints, generate result DAG construction code, and calculate static benefit from the source-pattern operation count plus the `benefitDelta`. Supplemental patterns run after result patterns but are not used as replacements.

Native code calls are expanded by substituting placeholders such as `$_builder`, `$_self`, and positional `$N` arguments. Result patterns map generated values back to source operation results; multi-result operations can be treated as packs or indexed explicitly with `$name__N`.

## Dependencies

The file includes `mlir/IR/OpBase.td`, so it relies on MLIR TableGen definitions for operations, constraints, predicates, and traits. The generated output depends on MLIR C++ pattern infrastructure, especially `PatternRewriter`.

## Integration Points

- DRR files in dialects include this file to define rewrite patterns.
- Generated C++ patterns integrate with `PatternMatch.h` and `RewritePatternSet`.
- `NativeCodeCall` bridges TableGen patterns to handwritten C++ helpers.
- `returnType` and `location` directives integrate with operation builders and assembly/location modeling.
- `either` and `variadic` shape matcher generation for operand matching.

## Risks

- Placeholder substitution in `NativeCodeCall` is string-based; malformed expressions become generated C++ compile errors.
- Multi-result replacement ordering can be subtle, especially when extra result patterns are used only to build helper operations.
- `either` is only a matcher directive for adjacent operands and is not equivalent to an operation having a `Commutative` trait.
- `variadic` only matches when the variadic operand length equals the listed sub-DAG length.
- Benefit tuning is static and can bias rewrite ordering in unexpected ways.

## Test/Build Signals

This TableGen file is guarded by `PATTERNBASE_TD`. Build coverage comes from running MLIR TableGen pattern generation and compiling generated rewrite code. Tests should include DRR files that cover symbol binding, repeated operand equality, multi-result replacements, native code calls, supplemental patterns, benefit deltas, `either`, `variadic`, explicit return types, and locations.
