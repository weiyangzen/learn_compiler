# Research: sources/newlib-cygwin/config/bootstrap-debug-ckovw.mk

## Purpose
`bootstrap-debug-ckovw.mk` checks that host and target files are built with an expected `-fcompare-debug` override during a full debug bootstrap.

## Important APIs/data structures
It defines `FORCE_COMPARE_DEBUG`, which sets and exports `GCC_COMPARE_DEBUG` if it is not already present. It appends that export block to `POSTSTAGE1_HOST_EXPORTS` and `BASE_TARGET_EXPORTS`.

## Control flow
When included, the fragment injects an environment assignment into host and target recursive builds. The commented-out `BOOT_CFLAGS` and `TFLAGS` examples document an alternate warning-based enforcement style.

## Dependencies
It depends on GCC honoring `GCC_COMPARE_DEBUG` and on the top-level make export variables used by recursive configure/make calls.

## Integration points
It is intended to be combined with `bootstrap-debug-lean` and `bootstrap-debug-lib`, extending their compare-debug coverage into exported recursive build environments.

## Risks
Environment overrides can affect subprojects that do not expect `GCC_COMPARE_DEBUG`. The default value is intentionally invalid-looking, so incorrect propagation should produce visible failures or warnings.

## Test/build signals
Recursive build logs should show `GCC_COMPARE_DEBUG` in the environment. Missing `-fcompare-debug` coverage should surface through compiler diagnostics or compare-debug failures.
