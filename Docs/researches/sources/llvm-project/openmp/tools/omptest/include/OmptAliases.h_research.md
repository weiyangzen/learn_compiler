# Research: sources/llvm-project/openmp/tools/omptest/include/OmptAliases.h

## Purpose
This header defines concise constants for common OMPT enum values to make ompTest assertions easier to read.

## Important APIs/data structures
It provides `constexpr` aliases for `ompt_scope_endpoint_t`, `ompt_target_t`, `ompt_target_data_op_t`, selected `ompt_callbacks_t`, `ompt_work_t`, and `ompt_sync_region_t` values.

## Control flow
There is no runtime control flow. All definitions are compile-time constants bound to OMPT enum values from `omp-tools.h`.

## Dependencies
The header depends only on `<omp-tools.h>` for enum definitions.

## Integration points
It is included by `OmptTester.h` and the test runner headers so tests can write names like `BEGIN`, `TARGET`, `H2D`, `WORK_LOOP`, and `SR_BARRIER` in assertion macros.

## Risks
Only a partial set of OMPT callback aliases is provided. As OpenMP/OMPT evolves, aliases may need updates to stay complete and readable for new tests.

## Test/build signals
Build signals are compile-time availability of the referenced OMPT enum members. Runtime behavior is unaffected because these are constants.
