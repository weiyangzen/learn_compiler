# Research: sources/llvm-project/polly/lib/External/isl/include/isl/polynomial.h

## Purpose
`polynomial.h` declares isl's quasi-polynomial APIs, including scalar qpolynomials, terms, piecewise qpolynomials, folded min/max/list qpolynomials, and union forms over multiple spaces. It supports construction, arithmetic, domain restriction, evaluation, simplification, bounds, parsing, printing, and traversal.

## Important APIs/Data Structures
Key types come from `polynomial_type.h`: `isl_qpolynomial`, `isl_term`, `isl_pw_qpolynomial`, `isl_qpolynomial_fold`, `isl_pw_qpolynomial_fold`, `isl_union_pw_qpolynomial`, and `isl_union_pw_qpolynomial_fold`. API groups cover context/space/dimension queries, constants and variables, arithmetic (`add`, `sub`, `mul`, `pow`, scale), special values (`infty`, `neginfty`, `nan`), dimension transformations, substitution, term traversal, evaluation at `isl_point`, gist/coalesce, conversions from constraints/affines/piecewise affines, piece traversal, fold construction and folding, bounds over sets/maps/union sets/maps, union aggregation, extraction by space, parameter alignment/drop, read/to-string/print/dump, and list declarations for polynomial families.

## Control Flow
Workflows usually build a polynomial on a domain space, combine it arithmetically, restrict or transform its domain, simplify it under a context, and evaluate or bound it. Piecewise and union APIs add traversal callbacks over pieces or member polynomials. Fold APIs carry an `enum isl_fold` mode and combine polynomials with min/max/list semantics. Most transformations consume input objects and return owned replacements.

## Dependencies
It includes `ctx.h`, `constraint.h`, `space_type.h`, `set_type.h`, `point.h`, `printer.h`, `union_set_type.h`, `aff_type.h`, `polynomial_type.h`, and `val_type.h`. It references maps, union maps, affine expressions, constraints, sets, union sets, spaces, points, values, and printers.

## Integration Points
The polynomial layer integrates with sets/maps for domains and application, with points for evaluation, with affine/constraint APIs for conversion, with streams/printers for I/O, and with `obj.h` for generic object dispatch. Bound APIs connect piecewise polynomials to set/map image computations.

## Risks
Space compatibility and parameter alignment are recurring hazards across arithmetic, union operations, and restriction. Piecewise and union operations can grow rapidly in number of pieces. Fold type mismatches can make combining invalid. Special values such as NaN and infinities require explicit checks. Callback traversal transfers ownership of pieces or terms to the callback.

## Test/Build Signals
Tests should cover scalar construction and arithmetic, term traversal, conversion from affine/constraint, piecewise domain operations, evaluation at points, fold min/max behavior, union extraction, parameter alignment, bounds with tightness flags, parser/printer round trips, and special values. Build signals include successful linkage of all list functions declared at the end of the header.
