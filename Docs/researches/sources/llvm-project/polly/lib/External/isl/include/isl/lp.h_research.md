# Research: sources/llvm-project/polly/lib/External/isl/include/isl/lp.h

## Purpose
`lp.h` declares the small public interface for optimizing affine objectives over basic sets using linear programming support. It exposes result-state constants and value-returning min/max helpers.

## Important APIs/Data Structures
`enum isl_lp_result` describes solver outcomes: `isl_lp_error`, `isl_lp_ok`, `isl_lp_unbounded`, and `isl_lp_empty`. The main APIs are `isl_basic_set_min_lp_val` and `isl_basic_set_max_lp_val`, each taking a kept `isl_basic_set` and kept `isl_aff` objective and returning an owned `isl_val`.

## Control Flow
Callers provide a basic set and objective affine expression. The implementation solves the LP internally and returns the optimum as an `isl_val`; exceptional states such as empty, unbounded, or error are represented through isl value conventions and/or implementation-level error handling rather than through the enum in these two prototypes.

## Dependencies
The header includes `isl/aff.h`, `isl/val_type.h`, and `isl/set_type.h`. It depends on the affine expression layer, value type declarations, and basic-set type declarations.

## Integration Points
This API is a narrow bridge between set constraints and objective evaluation. It is expected to be used by higher-level bound, scheduling, and polyhedral analysis code that needs scalar extrema over a basic set.

## Risks
The objective and basic set must live in compatible spaces. Unbounded or empty domains require careful caller handling because the exported functions return `isl_val *`, not the `isl_lp_result` enum directly. LP behavior can also depend on rational/integer semantics in the underlying basic set.

## Test/Build Signals
Tests should cover bounded min/max, empty sets, unbounded objectives, incompatible spaces, and rational-valued optima. Build coverage requires the affine, set, and value headers to compile cleanly together.
