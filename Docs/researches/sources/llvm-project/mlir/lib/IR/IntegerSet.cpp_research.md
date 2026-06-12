# Research: sources/llvm-project/mlir/lib/IR/IntegerSet.cpp

## Purpose

`IntegerSet.cpp` implements lightweight query and transformation methods for MLIR `IntegerSet`. Integer sets model affine constraints over dimension and symbol inputs, with each constraint marked as equality or inequality.

## Important APIs/data structures

- `IntegerSet` wraps `detail::IntegerSetStorage`, which stores dimension count, symbol count, affine constraints, and equality flags.
- `getNumDims()`, `getNumSymbols()`, and `getNumInputs()` expose input arity.
- `getNumConstraints()`, `getNumEqualities()`, and `getNumInequalities()` summarize constraint counts.
- `isEmptyIntegerSet()` compares against the canonical empty set for the same dimensions and symbols.
- `getConstraints()`, `getConstraint(unsigned)`, `getEqFlags()`, and `isEq(unsigned)` expose stored constraints and equality/inequality classification.
- `getContext()` retrieves the context from the first constraint.
- `walkExprs(function_ref<void(AffineExpr)>)` walks all affine expression trees in postorder.
- `replaceDimsAndSymbols(...)` substitutes dimension and symbol expressions and returns a new integer set with updated arity.

## Control Flow

Most methods are direct accessors over uniqued storage. Equality counting loops through constraints and increments for each true equality flag; inequality count is derived by subtraction. Empty-set detection constructs or retrieves the canonical empty set with the current input shape and compares uniqued handles. Expression walking iterates all constraints and delegates to each affine expression's walker. Replacement allocates a new constraint vector, applies affine expression replacement to each constraint, and rebuilds an `IntegerSet` with the provided result dimension and symbol counts while preserving equality flags.

## Dependencies

The file depends on `mlir/IR/IntegerSet.h`, private `IntegerSetDetail.h`, affine expression APIs, MLIR context access through affine expressions, and standard LLVM `ArrayRef`/small-vector-style containers from the public API.

## Integration Points

Integer sets are used by affine dialect constructs, analyses, parsers, printers, and transformations that reason about affine constraints. The replacement API integrates with affine map/expression substitution workflows. `walkExprs()` lets clients analyze or rewrite expression structure without directly inspecting storage internals.

## Risks

`getContext()` assumes there is at least one constraint because it reads constraint zero; callers must avoid it on empty constraint lists unless the broader API guarantees a sentinel or nonempty set. Equality flags must remain aligned with the constraint array. Replacement must pass correct result dimension/symbol counts; otherwise returned constraints may reference inputs outside the declared arity. Empty-set comparison depends on canonical construction semantics.

## Test/build signals

Build signals include successful compilation with `IntegerSetDetail.h` into `MLIRIR`. Tests should cover sets with mixed equalities and inequalities, empty sets, expression walking order, dimension/symbol replacement, equality flag preservation, and edge cases with no constraints or all constraints of one kind. Parser/printer round trips for integer sets provide integration coverage.
