# Research: sources/newlib-cygwin/config/bootstrap-debug-lib.mk

## Purpose
`bootstrap-debug-lib.mk` extends debug comparison to target libraries, checking that stage3 target library code is unchanged when built with `-g0`.

## Important APIs/data structures
It modifies `STAGE1_TFLAGS`, `STAGE2_TFLAGS`, and `STAGE3_TFLAGS` with `-g0` and `-fcompare-debug` variants. It also sets `do-compare` to `$(SHELL) $(srcdir)/contrib/compare-debug $$f1 $$f2`.

## Control flow
The fragment changes target flags used by recursive target library builds. During compare, it delegates object comparison to the debug-aware helper rather than byte-for-byte comparison.

## Dependencies
It depends on GCC target-library builds honoring `TFLAGS`, support for `-fcompare-debug`, and the `contrib/compare-debug` script.

## Integration points
It plugs into `BASE_TARGET_EXPORTS`, stage target flag propagation, and top-level bootstrap compare rules.

## Risks
Some target startup files or libraries may intentionally require debug flags to remain disabled; this is why the fragment uses `-g0` rather than `-gtoggle`. Target-specific build systems may not propagate `TFLAGS` uniformly.

## Test/build signals
Target library compile commands should include the stage-specific compare-debug flags. `make compare` should use `compare-debug` and report no code-generation differences.
