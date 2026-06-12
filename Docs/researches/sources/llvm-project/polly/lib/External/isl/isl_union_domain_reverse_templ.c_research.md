# Research: sources/llvm-project/polly/lib/External/isl/isl_union_domain_reverse_templ.c

## Purpose
This template generates `isl_union_*_domain_reverse`, which reverses wrapped binary-relation domains for all applicable parts of a union expression.

## Important APIs/Data Structures
Macros define `UNION` and `PART`. The generated helpers include `select_domain_is_wrapping_entry`, which calls `isl_space_domain_is_wrapping` on each part space, and `domain_reverse_entry`, which calls `PART_domain_reverse`. The public function uses `S(UNION,transform_control)`.

## Control Flow
`FN(UNION,domain_reverse)` constructs a transform control with a filter for parts whose domain wraps a binary relation and a transform callback that reverses that domain. It delegates iteration and collection to `FN(UNION,transform)`.

## Dependencies
The includer must provide union transform infrastructure, `PART_domain_reverse`, `PART_peek_space`, and macro helpers from `isl_union_macro.h` or equivalent.

## Integration Points
This template implements union-level domain reversal by reusing part-level reversal. It is exercised by reverse tests in the C++ regression suite for wrapped domains.

## Risks
Parts whose domains are not wrapping are skipped. If callers expect errors for unsupported parts rather than filtering, this behavior must be understood. Correctness also depends on the union transform preserving unaffected metadata.

## Test/Build Signals
Generated tests should show wrapped domains reversed and unrelated parts omitted or unaffected according to transform semantics.
