# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/IntegerRelation.cpp

## Purpose
This file implements integer relations and integer polyhedra as Presburger constraint systems over domain, range, symbol, and local variables. It provides construction, mutation, emptiness checks, sampling, projection, simplification, local floor-division handling, bounds, relation algebra, and formatted diagnostics.

## Important APIs/data structures
- `IntegerRelation` stores a `PresburgerSpace`, inequality matrix, and equality matrix.
- `IntegerPolyhedron` is the set-oriented specialization with no domain variables.
- `CountsSnapshot` captures variable and constraint counts for later truncation.
- `DivisionRepr` and `MaybeLocalRepr` represent local variables that can be described as floor divisions.
- `SymbolicLexOpt`, `PWMAFunction`, `MultiAffineFunction`, `Simplex`, `LexSimplex`, and `SymbolicLexSimplex` support optimization, sampling, and symbolic lexicographic extrema.
- Core methods include `append`, `intersect`, `isEqual`, `isSubsetOf`, `findIntegerSample`, `projectOut`, `fourierMotzkinEliminate`, `gaussianEliminate`, `removeRedundantConstraints`, `simplify`, `unionBoundingBox`, `compose`, `inverse`, `rangeProduct`, and `mergeAndCompose`.

## Control Flow
Basic mutation updates both the space and matrices: variable insertion/removal changes matrix columns, constraint insertion appends rows, and variable swaps/conversions reorder columns and `PresburgerSpace` metadata together. Constraint simplification normalizes rows by GCD, tightens integer inequalities, performs Gaussian elimination, removes duplicate/redundant constraints, and repeats to a fixed point in `simplify`.

Emptiness first uses cheap checks: equality GCD tests and trivially invalid constant rows. It then eliminates redundant locals, applies Gaussian elimination where possible, and falls back to Fourier-Motzkin elimination with a constraint-explosion safeguard. Integer sampling uses `Simplex` directly for bounded sets. For unbounded sets, it computes bounded directions, creates a unimodular column-echelon transform, samples the bounded prefix, substitutes it into the transformed relation, samples the remaining full-dimensional cone by shrinking and rounding, then maps the result back through the transform.

Projection prefers Gaussian elimination for variables with equalities and uses Fourier-Motzkin for the rest. Relation operations convert variables among domain/range/local kinds to express domain/range intersection, inverse, composition, applying relations to domains/ranges, and range products.

## Dependencies
The file includes Presburger headers for `Fraction`, `LinearTransform`, `PWMAFunction`, `PresburgerRelation`, `PresburgerSpace`, `Simplex`, and `Utils`, plus LLVM dense containers, bit vectors, sequences, debug logging, and raw streams. It relies on `IntMatrix` operations, especially row/column mutation and Hermite normal form through `LinearTransform`, and on Presburger set/relation wrappers for exact equality, subset, and subtraction.

## Integration Points
This is the central implementation backing most Presburger analyses in this subset. `FlatLinearValueConstraints.cpp` builds on `IntegerPolyhedron`/`IntegerRelation` for affine constraints. `LinearTransform.cpp` applies transforms to relations during unbounded sampling. `Barvinok.cpp` uses `IntegerPolyhedron` and `PresburgerSet` for active regions. Higher-level Presburger relation and set APIs wrap this class for boolean set operations.

## Risks
- Variable kind ordering is fundamental; columns must remain synchronized with `PresburgerSpace`.
- Fourier-Motzkin projection can be conservative for integer spaces and can grow exponentially; the implementation includes a heuristic explosion guard.
- Some local variables may lack floor-division representations, limiting exact conversion and simplification.
- `unionBoundingBox` only supports local-free systems and requires comparable constant/symbolic bounds.
- Several methods mutate `this` while computing answers, so callers often use copies for query-style APIs.
- Constraint duplicate detection and row hashing depend on stable matrix row storage.

## Test/build signals
This file is compiled into `MLIRPresburger`. Important tests include variable insertion/removal/conversion invariants, GCD emptiness, Gaussian elimination, Fourier-Motzkin projection with exact and inexact integer shadows, local floor-div/modulo representation, integer sampling for bounded and unbounded sets, relation composition/inversion, bounding-box union, duplicate/redundant constraint removal, and `print` output. Debug channels use `DEBUG_TYPE "presburger"` and temporarily `"fm"` for Fourier-Motzkin tracing.
