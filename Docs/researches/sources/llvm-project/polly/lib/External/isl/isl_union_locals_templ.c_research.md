# Research: sources/llvm-project/polly/lib/External/isl/isl_union_locals_templ.c

## Purpose
This template generates a union-level predicate that reports whether any part of a union expression involves local variables, specifically integer divisions.

## Important APIs/Data Structures
Macros select `UNION`, `PW`, and `BASE`. The helper `FN(UNION,no_locals_el)` calls `FN(PW,involves_locals)` for a part and negates it. The public `FN(UNION,involves_locals)` calls `FN(FN(UNION,every),BASE)`.

## Control Flow
The union predicate asks whether every part has no locals. It then negates that result, so the final answer is true when at least one part involves locals and false when none do.

## Dependencies
The includer must provide part-level `involves_locals`, union-level `every_<base>`, and macro naming infrastructure. It depends on `isl_bool_not` for boolean negation.

## Integration Points
This template lifts local-variable detection from piecewise parts to union containers, enabling callers to quickly reject or handle expressions with integer divisions.

## Risks
Error propagation relies on `isl_bool_not`; if the `every` call returns error, the negation must preserve error semantics. The predicate is only as accurate as the part-level `involves_locals`.

## Test/Build Signals
Generated tests should include an empty/no-local union, a union with one local-containing part, and an error path from part traversal if possible.
