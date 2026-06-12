# Research: sources/llvm-project/mlir/include/mlir/Analysis/Presburger/PWMAFunction.h

## Purpose
`PWMAFunction.h` declares support for multi-affine and piecewise multi-affine integer functions over Presburger domains. These abstractions represent affine tuple outputs, optionally split across disjoint Presburger regions.

## Important APIs/Data Structures
`OrderingKind` enumerates equality, inequality, and ordering predicates for lexicographic comparisons. `MultiAffineFunction` stores a `PresburgerSpace`, an output `IntMatrix`, and division representations for local variables. It exposes domain/output counts, space accessors, output rows, division access, output removal, division merging, point evaluation, equality over optional domains, subtraction, lexicographic comparison-set construction, relation conversion, and printing.

`PWMAFunction::Piece` pairs a `PresburgerSet` domain with a `MultiAffineFunction` output and can check domain/output compatibility. `PWMAFunction` stores a local-free function space and a vector of pieces. It exposes piece insertion, counts, output removal, domain/output spaces, domain union, point evaluation, all-piece access, equality, union-lexmin, union-lexmax, and printing.

## Control Flow
For a `MultiAffineFunction`, evaluation computes each output row on the provided domain point, including local division values as represented by `DivisionRepr`. Equality checks compare spaces and outputs, optionally restricted by an integer polyhedron or Presburger set. Lexicographic comparison builds a Presburger set describing where one output tuple precedes another.

For `PWMAFunction`, callers add disjoint pieces. Evaluation searches pieces for a domain containing the point and returns the corresponding output if found. Union lexmin/lexmax combines two partial functions by keeping single-defined regions and using a tie-break set on overlapping regions.

## Dependencies
The header depends on `IntegerRelation.h` and `PresburgerRelation.h`, and therefore on Presburger spaces, sets, matrices, division representations, and `DynamicAPInt`.

## Integration Points
Symbolic lexmin/lexmax results, affine map conversions, dependence analysis, and Presburger relation transformations can use these function types to carry piecewise affine witnesses or bounds. `MultiAffineFunction::getAsRelation` connects function objects back to relation algebra.

## Risks
`PWMAFunction` requires pieces to have disjoint domains; behavior is undefined if they overlap. Piece domains need not cover all points, so evaluation can return no value. Union lexmin/lexmax currently does not support pieces containing divisions. `getOutputSpace` in `PWMAFunction` returns `space.getDomainSpace()` in this header, which is suspicious and should be verified against implementation/tests. Consistency is assertion-heavy.

## Test/Build Signals
Tests should cover point evaluation, output removal, MAF equality on full and restricted domains, division merging, relation conversion, lexicographic comparison sets, PWMA disjoint pieces, partial-domain evaluation, equality across differently partitioned functions, and union lexmin/lexmax without divisions. A focused test should confirm the intended output-space accessor behavior.
