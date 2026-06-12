# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/Simplex.cpp

## Purpose

`Simplex.cpp` implements rational and integer simplex machinery for Presburger analysis. It supports feasibility, optimization, redundancy checks, inequality classification, lexicographic rational/integer minimization, symbolic lexicographic minimization over parameter domains, generalized basis reduction, and branch-and-bound integer sample search.

This is the computational engine used by higher-level Presburger relations for emptiness, set subtraction, coalescing, symbolic lexopt, and sample finding.

## Important APIs/data structures

- `SimplexBase` owns the tableau, unknown metadata, row/column mappings, undo log, redundant-row count, symbol count, and empty-state flag.
- `Simplex::Unknown` represents variables and constraints, with orientation (`Row` or `Column`), restrictedness, position, and symbol status.
- `Simplex` provides constraint insertion, pivoting, optimization, sample finding, redundancy detection, inequality typing, and subset checks.
- `LexSimplexBase` and `LexSimplex` add Big-M lexicographic behavior and Gomory-style cuts for integer lexicographic minima.
- `SymbolicLexSimplex` handles parameterized lexopt by splitting symbol domains and recording `PWMAFunction` output pieces.
- `SimplexRollbackScopeExit`, snapshots, `undoLog`, and saved bases support scoped rollback for speculative queries.
- `GBRSimplex` is an internal helper for generalized basis reduction during integer sample search.
- `MaybeOptimum<T>` return values distinguish empty, unbounded, and bounded optima.

## Control Flow

Construction initializes all variables in column orientation and creates fixed tableau columns for denominator and constant; lexicographic mode adds a Big-M column. Symbol-marked variables are moved into the symbol column prefix.

Adding a row expands the tableau and rewrites coefficients for variables that are currently basic rows. In Big-M mode, non-symbol variables are represented as `M + x`, so a Big-M coefficient is added. Inequality insertion adds a restricted constraint and restores consistency; equality insertion adds both signs as inequalities.

Pivoting swaps a row unknown with a column unknown, transforms the pivot row, then updates every other row using exact integer tableau arithmetic and row normalization. Standard `Simplex` chooses pivots based on direction and bounding rows. `LexSimplexBase` chooses pivots that preserve a lexicopositive basis transform.

Optimization temporarily adds an objective row, pivots until no improving pivot exists, and returns bounded, unbounded, or empty. Redundancy detection computes whether constraints can go negative; redundant rows are moved to a prefix and logged for rollback.

Integer lexicographic minimization first restores rational consistency. If a basic variable has a fractional value, it adds a cut that removes the current rational point while preserving integer points, and repeats until an integral lexicographic sample is found or emptiness is proven.

Symbolic lexicographic minimization iteratively simulates recursion. It checks the symbol domain for empty cases, performs non-branching pivots for always-violated rows, splits the domain when a row is sometimes violated, adds symbolic cuts for fractional symbolic samples, and records each final affine output as a `PWMAFunction` piece.

`findIntegerSample()` uses branch-and-bound over a mutable basis. It computes rounded integer bounds for each basis direction, applies generalized basis reduction when a range has multiple integer values, adds equality assignments, and backtracks with snapshots until an integral sample is found or all assignments fail.

## Dependencies

- `Fraction`, `DynamicAPInt`, and `IntMatrix` provide exact arithmetic and tableau storage.
- `IntegerRelation` supplies constraints, spaces, local divisions, and truncation/snapshot state for symbolic domain tracking.
- `PresburgerSpace` describes result spaces for symbolic lexopt.
- `Utils.h` supplies coefficient complement, normalization, floor division, and division helpers.
- LLVM ADTs provide vectors, bit vectors, optionals, tuple utilities, and printing.

## Integration Points

- `PresburgerRelation` uses `Simplex` for set difference pruning, redundancy marking, coalescing, and emptiness/sample checks.
- `IntegerRelation` callers can build a simplex from relation constraints and call optimization or sample APIs.
- `SymbolicLexSimplex::recordOutput()` emits `PWMAFunction` pieces for symbolic lexicographic optimization results.
- `Simplex::findIneqType()` is central to coalescing and cut/separate/redundant classification.
- Debug printing exposes tableau state through LLVM streams for Presburger diagnostics.

## Risks

- Tableau invariants are subtle: row/column unknown maps, denominators, redundant-row prefix, and symbol columns must stay synchronized through every pivot and rollback.
- Big-M lexicographic behavior depends on symbolic coefficient conventions; treating symbols like regular variables would break lexopt.
- Integer sample search assumes bounded directions after its bound checks and can be expensive despite basis reduction.
- `SymbolicLexSimplex` mutates both `domainSimplex` and `domainPoly`; their snapshots must remain paired across domain splits and cuts.
- Several algorithms are iterative versions of recursive logic; off-by-one errors in level/stack management can drop branches or fail to restore state.
- Many invalid states are guarded by assertions, so release builds rely on upstream callers to honor dimensionality and positivity preconditions.

## Test/build signals

- Tests should cover rational feasibility, bounded/unbounded optima, equality insertion, rollback snapshots, redundancy detection, inequality classification, rational and integer samples, branch-and-bound backtracking, and generalized basis reduction paths.
- Lexicographic tests should include rational lexmin, integer lexmin requiring cuts, unbounded lexopt, and symbolic domain splits.
- Relation-level tests for subtraction and coalescing indirectly validate `Simplex` behavior.
- Assertion-enabled builds are valuable for catching bad dimensions, invalid pivots, negative denominators, and rollback basis restoration issues.
