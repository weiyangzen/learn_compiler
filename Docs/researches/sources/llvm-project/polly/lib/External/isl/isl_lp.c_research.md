# Research: sources/llvm-project/polly/lib/External/isl/isl_lp.c

## Purpose
`isl_lp.c` implements linear-programming optimization helpers over isl basic maps/sets and maps/sets. It solves affine objectives with rational denominators and exposes higher-level min/max value APIs for basic sets and affine objectives.

## Important APIs/Data Structures
- Core solver APIs: `isl_basic_map_solve_lp`, `isl_basic_set_solve_lp`, `isl_map_solve_lp`, and `isl_set_solve_lp`.
- Value APIs: `isl_basic_set_min_lp_val` and `isl_basic_set_max_lp_val`.
- Internal `isl_tab_solve_lp` uses `struct isl_tab` tableau solving and optional sample solution extraction.
- Uses `enum isl_lp_result` to report `ok`, `empty`, `unbounded`, or `error` outcomes.

## Control Flow
- Basic-map solving optionally negates the objective for maximization, runs Gaussian cleanup, builds an `isl_tab`, minimizes the objective, optionally reads a sample solution, restores objective sign, and fixes the optimum sign for max.
- Basic-set and set solving convert sets to maps through included conversion templates.
- Map solving iterates over each basic map, expands the objective with zero coefficients for local divs when needed, solves each part, and compares rational optima to keep the best result and solution.
- Higher-level value solving aligns parameters and local divs between a basic set and objective affine, calls the LP solver, then maps results to normalized `isl_val`, NaN for empty, and signed infinity for unbounded.

## Dependencies
- Includes private context/map/local-space/affine/matrix/value/vector headers, `isl/lp.h`, `isl_seq.h`, `isl_options_private.h`, and `isl_tab.h`.
- Includes `bset_to_bmap.c` and `set_to_map.c` templates for conversion helpers.
- Uses `isl_merge_divs` from local-space code to align divs.

## Integration Points
- Provides private LP services used by optimization, scheduling, dependence analysis, or any caller needing min/max affine values over polyhedral domains.
- Bridges public `isl_aff`/`isl_basic_set` objects with the lower-level tableau implementation.
- Returns `isl_val` for APIs that need exact rational extrema rather than raw `isl_int` numerator/denominator pairs.

## Risks
- `isl_tab_solve_lp` mutates the objective vector in place for maximization and must restore it before returning.
- Map-level solving must handle empty pieces, unbounded pieces, and rational comparison across different denominators.
- Objective extension for local div coefficients must match the maximum number of divs across basic maps.
- Parameter and div alignment before value solving is required; mismatched spaces are rejected.

## Test/Build Signals
- Tests should cover min/max over empty, bounded, and unbounded domains; maps with multiple basic maps; objectives with local divs; rational denominator results; and sample solution extraction.
- Build/link signals include successful inclusion of conversion templates and availability of tableau solver functions.
