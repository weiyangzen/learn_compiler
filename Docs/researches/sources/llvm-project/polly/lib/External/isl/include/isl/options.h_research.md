# Research: sources/llvm-project/polly/lib/External/isl/include/isl/options.h

## Purpose
`options.h` declares global/contextual isl option accessors for error behavior, bounds, scheduling algorithm selection, and selected simplification settings.

## Important APIs/Data Structures
The file forward-declares `struct isl_options` and uses `ISL_ARG_DECL` to expose argument parsing metadata. Option constants include bound modes (`ISL_BOUND_BERNSTEIN`, `ISL_BOUND_RANGE`), error handling (`ISL_ON_ERROR_WARN`, `CONTINUE`, `ABORT`), and schedule algorithms (`ISL_SCHEDULE_ALGORITHM_ISL`, `FEAUTRIER`). Each option has `isl_options_set_*` and `isl_options_get_*` functions taking `isl_ctx *`.

## Control Flow
Callers set options on an `isl_ctx` before running algorithms, then later computations read those values through the same context. Setters return `isl_stat`, while getters return integer option values.

## Dependencies
It includes `isl/arg.h` and `isl/ctx.h`. It depends on isl's argument registration mechanism and context-owned option storage.

## Integration Points
The options affect algorithms declared in other headers, especially polynomial bounds, error reporting, scheduling, PIP symmetry, and coalescing behavior. `schedule.h` and `schedule_node.h` declare additional schedule/tile options using the same pattern.

## Risks
Options are integer-valued, so invalid values can be passed unless implementations validate them. Since options live on the context, unrelated computations sharing one context can influence each other. Error-mode changes can turn recoverable diagnostics into aborts.

## Test/Build Signals
Tests should set/get each option, reject invalid values if implementations do so, and verify algorithms observe relevant settings. Build checks should confirm `ISL_ARG_DECL` expansion and C/C++ inclusion.
