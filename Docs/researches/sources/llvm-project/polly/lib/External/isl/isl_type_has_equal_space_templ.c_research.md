# Research: sources/llvm-project/polly/lib/External/isl/isl_type_has_equal_space_templ.c

## Purpose
This template generates a predicate that checks whether two isl objects have equal spaces.

## Important APIs/Data Structures
Macro parameters `TYPE_PAIR`, `TYPE1`, and `TYPE2` define the generated function. Optional macro `PEEK_SPACE` defaults to `peek_space`, allowing includers to use an alternate space accessor. The implementation compares `isl_space *` values with `isl_space_is_equal`.

## Control Flow
The generated function peeks the spaces from both objects and returns the isl boolean result of comparing them. It does not allocate new spaces or perform additional validation.

## Dependencies
The includer must define the type macros and ensure the concrete types provide the selected space peek API. It depends on `isl_space_is_equal`.

## Integration Points
This is a reusable generated primitive for type-specific compatibility checks. It is often paired with `isl_type_check_equal_space_templ.c` to turn predicate failure into an error status.

## Risks
Since it uses borrowed spaces, correctness depends on both objects being valid and the peek accessors returning comparable spaces. It also performs full `isl_space_is_equal`, which may be stricter than tuple-only matching needed by some APIs.

## Test/Build Signals
Generated code should compile for each concrete type pair. Runtime tests should verify true for matching spaces and false for mismatched tuple or parameter spaces.
