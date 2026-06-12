# Research: sources/llvm-project/mlir/lib/Analysis/Presburger/PresburgerRelation.cpp

## Purpose

`PresburgerRelation.cpp` implements finite unions of `IntegerRelation` disjuncts. It provides the core set/relation algebra for MLIR Presburger analysis: union, intersection, domain/range restriction, inverse, composition, complement, subtraction, equality/subset checks, emptiness/sample queries, coalescing, simplification, and `PresburgerSet` wrappers.

The file also contains the main algorithms for set difference with local floor divisions and for coalescing adjacent or overlapping convex disjuncts.

## Important APIs/data structures

- `PresburgerRelation` owns a `PresburgerSpace space` without locals and a `SmallVector<IntegerRelation> disjuncts`.
- `unionInPlace()`, `unionSet()`, `intersect()`, `subtract()`, `complement()`, `coalesce()`, and `simplify()` are the primary algebra APIs.
- `intersectDomain()` and `intersectRange()` adapt `PresburgerSet`s into relation spaces.
- `inverse()`, `compose()`, `applyDomain()`, and `applyRange()` implement relation composition workflows.
- `findSymbolicIntegerLexMin/Max()` merges per-disjunct symbolic lexicographic optima through `PWMAFunction::unionLexMin/Max()`.
- `getSetDifference()` is the internal iterative algorithm for `b \ s`.
- `SetCoalescer` is an internal helper that removes empty/subset disjuncts and merges convex-compatible disjuncts using `Simplex`.
- `PresburgerSet` is implemented as a constrained wrapper around `PresburgerRelation`.

## Control Flow

Construction from an `IntegerRelation` strips locals from the relation space and adds the relation as a disjunct. Most mutating space operations update every disjunct and then update the owning `PresburgerSpace`.

Union is mostly append-based, with obvious empty/universe/equality shortcuts. Intersection forms the pairwise intersection of all disjuncts and discards empty intersections. Domain/range methods project or adapt spaces by inserting variables and inverting where needed.

Composition loops over disjunct pairs, composes each `IntegerRelation`, and unions non-empty results into a relation whose domain comes from the left operand and range from the right operand. `applyDomain()` implements domain application as inverse-compose-inverse; `applyRange()` delegates directly to `compose()`.

Set difference is handled by `getSetDifference()`. For each subtrahend disjunct, it merges locals/divisions into the base relation, adds division constraints that must hold in every partition, uses `Simplex` to skip empty intersections and mark redundant inequalities, then iteratively simulates recursion over the first violated inequality of the subtrahend. Each branch adds either a complement inequality or the original inequality, rolling back both `Simplex` and `IntegerRelation` state via snapshots. The result is simplified before return.

`SetCoalescer` constructs simplices for non-empty disjuncts, classifies inequalities as redundant, cutting, or separate against another simplex, erases contained disjuncts, and tries the cut-case merge when all cutting facets are contained in the other polyhedron.

## Dependencies

- `IntegerRelation` supplies convex relation constraints, local division representations, projection/domain/range operations, and simplification.
- `PWMAFunction` is used for symbolic lexicographic optimum results.
- `PresburgerSpace` defines compatibility and relation/set space shape.
- `Simplex` is used for emptiness, redundancy, inequality typing, and coalescing.
- `Utils.h` provides division-bound and coefficient-complement helpers.
- LLVM ADTs provide vectors, bit vectors, function references, and printing.

## Integration Points

- Other Presburger files use `PresburgerRelation` as the general finite-union representation.
- `PWMAFunction::getDomain()` and equality logic call into `PresburgerSet` operations implemented here.
- `Simplex` depends on this layer indirectly through `IntegerRelation` and is also used here to accelerate and prove subtraction/coalescing facts.
- `PresburgerSet` factory and wrapper methods expose set-only versions of relation operations to callers.

## Risks

- `getSetDifference()` is complex and stateful. Correctness depends on snapshots for both `Simplex` and `IntegerRelation` staying paired with each simulated recursion level.
- Subtraction with locals requires division representations. The code asserts when a subtrahend local representation cannot be found.
- Coalescing intentionally skips disjuncts with local variables; callers may see less simplification for relations with locals.
- `computeVolume()` returns an overapproximation for overlapping disjuncts and rejects symbols through an assertion.
- Obvious equality/universe checks are syntactic or shallow and should not be treated as complete semantic checks.
- `findSymbolicIntegerLexOpt()` intersects unbounded domains across disjuncts while unioning optima; changes to lexopt semantics need careful review.

## Test/build signals

- Tests should cover union/intersection/subtraction with overlapping and non-overlapping disjuncts, locals represented by divisions, equalities treated as paired inequalities, and complement of relations with divisions.
- Coalescing tests should include containment, cut-facet merge, separate inequalities, empty disjunct removal, and local-variable non-coalescing behavior.
- Assertion builds help catch incompatible spaces and unsupported local representations.
- Build signals come from MLIR Presburger analysis targets and clients that instantiate `PresburgerSet` wrappers.
