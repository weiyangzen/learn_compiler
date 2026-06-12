# Research: sources/llvm-project/polly/lib/External/isl/basis_reduction_tab.c

## Purpose
This file adapts the generic generalized basis reduction template to isl's tableau implementation. It supplies LP operations used to compute reduced bases for integer-programming sets.

## Important APIs/data structures
The central data structure is `struct tab_lp`, holding an isl context, product tableau, row vector, undo stack, objective, temporary integers, dimension counts, constraint offset, and fixed-objective flag. It defines the `GBR_*` macro layer for GMP or imath rationals, maps template hooks to local functions, and includes `basis_reduction_templ.c`.

## Control flow
`init_lp` creates a Cartesian-product tableau from the input tableau and prepares storage. `solve_lp` installs the objective across both halves of the product, calls `isl_tab_min`, captures the optimum, and detects fixed integer values using a sample. `cut_lp_to_hyperplane` fixes both halves to a hyperplane when a direction is fixed. Row add/delete uses tableau snapshots and rollback. `get_alpha` extracts dual coefficients for the template algorithm.

## Dependencies
It depends on isl private map/tableau/vector/integer internals, `isl_config.h` feature choices, and either GMP or imath rational APIs. It directly includes the template implementation after defining its backend contract.

## Integration points
The included template exposes `isl_tab_compute_reduced_basis` and `isl_basic_set_reduced_basis`, used by isl optimization and scanning internals. Polly receives this through the bundled `PollyISL` library.

## Risks
This is private algorithmic code with manual memory management and rollback semantics. Any mismatch in rational macros, tableau dimensions, or constraint offsets can produce wrong bases or leaks. Small-int optimization changes the integer reference macros, increasing configuration sensitivity.

## Test/build signals
Build signals include successful compilation under imath and any GMP configuration. Runtime signals come from isl tests involving reduced bases, bounded basic sets, integer programming, and scheduler/scanner behavior that depends on basis reduction.
