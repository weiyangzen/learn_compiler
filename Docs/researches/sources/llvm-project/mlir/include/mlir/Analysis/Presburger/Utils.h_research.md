# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/Utils.h

## Purpose
This header declares general utilities shared by the Presburger library. It provides result wrappers for optimization, local floor-division representation storage and discovery, coefficient normalization helpers, inequality manipulation, arithmetic helpers, and aligned printing support.

## Important APIs/Data Structures
`OptimumKind` distinguishes `Empty`, `Unbounded`, and `Bounded` optimization results. `MaybeOptimum<T>` wraps an optional optimum with this three-way state and exposes kind predicates, bounded accessors, dereference operators, equality, and `map` to transform bounded results while preserving empty/unbounded states.

`ReprKind` and `MaybeLocalRepr` describe whether a local variable representation came from an inequality pair, equality, or no representation. The union stores either an equality index or lower/upper inequality indices.

`DivisionRepr` stores floor-division representations for local variables. Its `IntMatrix dividends` stores coefficients ordered as non-local vars, local vars, constant, and `denoms` stores positive denominators or zero for unknown representations. It exposes representation queries, dividend/denominator access, `divValuesAt`, `setDiv`, normalization, insertion, duplicate removal with a merge callback, and printing.

Utility functions include `getDivUpperBound`, `getDivLowerBound`, `getSubrangeBitVector`, vector conversions between `int64_t` and `DynamicAPInt`, `computeSingleVarRepr`, `mergeLocalVars`, `gcdRange`, `normalizeRange`, `normalizeDiv`, `getNegatedCoeffs`, `getComplementIneq`, `dotProduct`, `multiplyPolynomials`, and `isRangeZero`.

`PrintTableMetrics`, `updatePrintMetrics`, and `printWithPrintMetrics` support aligned table-style output for arbitrary streamable values.

## Control Flow
Floor-division support starts with coefficient arrays describing `q = expr floordiv d`. `getDivUpperBound` and `getDivLowerBound` convert that representation into the two quotient-remainder inequalities. `computeSingleVarRepr` inspects an `IntegerRelation` and already discovered local representations to see whether one variable can be expressed as a floor division; it fills dividend/divisor outputs and returns index metadata.

`DivisionRepr` accumulates these representations, then callers can normalize rows, insert new local divisions, evaluate represented division values at a non-local point, or remove duplicate divisions. Duplicate removal delegates relation-specific side effects to the supplied `merge(i, j)` callback.

Normalization helpers compute GCDs over coefficient ranges, divide common factors, and keep denominators positive. Complement and negation helpers generate related integer inequalities for set operations and case splitting.

## Dependencies
The header depends on `mlir/Analysis/Presburger/Matrix.h`, LLVM `DynamicAPInt`, `SmallBitVector`, STL extras, `raw_ostream`, `std::optional`, and standard strings. It forward-declares `IntegerRelation` and uses Presburger `Fraction`, `IntMatrix`, MLIR/LLVM `ArrayRef`, `MutableArrayRef`, and `SmallVector`.

## Integration Points
`Simplex.h` consumes `MaybeOptimum` and `getSubrangeBitVector`. Relation and polyhedron code use `DivisionRepr`, `computeSingleVarRepr`, and `mergeLocalVars` to manage local variables and floor divisions across operations such as union, projection, and canonicalization.

Printing helpers are intended for matrix/tableau diagnostics. Arithmetic helpers are shared by analyses needing exact integer or rational coefficient manipulation.

## Risks
Several APIs rely on coefficient ordering conventions and positive denominator preconditions. A denominator of zero means "no representation" in `DivisionRepr`; accidentally treating it as a real divisor would be unsound. `MaybeOptimum::getOptimumIfBounded` returns `optimum` without checking kind, so callers should prefer kind checks or bounded accessors when correctness matters.

Duplicate division merging is callback-controlled. If the callback mutates an `IntegerRelation` inconsistently with the `DivisionRepr` merge, local-variable positions can diverge.

## Test/Build Signals
Build signals are template instantiation of `MaybeOptimum`, printing templates, and all declaration users. Tests should cover bounded/empty/unbounded optimization wrappers, floor-div bound generation, local representation discovery from inequalities and equalities, duplicate division merging, normalization of signed coefficients and denominators, complement inequalities, polynomial multiplication, and aligned printing.
