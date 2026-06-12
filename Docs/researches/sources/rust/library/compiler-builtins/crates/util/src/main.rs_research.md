# Research: sources/rust/library/compiler-builtins/crates/util/src/main.rs

## Purpose

This CLI evaluates libm, musl, or MPFR implementations for a named operation and prints detailed float classifications for supplied inputs.

## Important APIs/Data Structures

Major APIs are `main`, `do_eval`, `do_classify`, `classify_print`, `ParseTuple`, tuple-parse macros, `parse`, optional `parse_rug`, `FromStrRadix`, and `strip_radix_prefix`. The `handle_call` callback macro is expanded across all operations by `libm_macros::for_each_function!`.

## Control Flow

`main` normalizes comma-suffixed arguments and dispatches to `eval/x` or `print/p`. `do_eval` expands a callback over all operations, matches the requested name, parses inputs into the generated `RustArgs` tuple, selects libm/musl/MPFR basis, calls the routine, and prints debug plus hex output. `do_classify` parses typed suffixed float inputs and prints representation properties.

## Dependencies

Dependencies include `cfg_if`, `libm` support traits and hex parsers, `libm-test` operation traits, `builtins_wrapper`, optional `musl_math_sys`, optional Rug/az casting, and macro-generated operation metadata.

## Integration Points

This command integrates generated operation metadata, musl wrappers, MPFR routines, and compiler-builtins wrappers into a single developer debugging surface.

## Risks

Runtime panics are used for invalid command shapes, disabled bases, wrong arity, and unavailable f16/f128 parsing. `strip_radix_prefix` does not handle negative hex prefixes even though `parse` accepts `-0x`, which is a parsing edge risk for signed bit inputs.

## Test/Build Signals

Signals are manual CLI runs. Build coverage depends on feature combinations: default, no musl, no MPFR, and unstable float cfgs.
