# Research: sources/rust/library/compiler-builtins/builtins-test/benches/float_sub.rs

## Purpose

This Criterion benchmark validates and times floating-point subtraction intrinsics.

## Important APIs/Data Structures

The file defines `sub_f32`, `sub_f64`, and cfg-gated `sub_f128` through `float_bench!`. Compiler-builtins paths include `sub::__subsf3`, `sub::__subdf3`, and `sub::__subtf3` or PowerPC `__subkf3`.

## Control Flow

Macro-generated functions check compiler-builtins against system and assembly references, then create Criterion benchmark groups. `float_sub` invokes f32/f64 and optional f128 benches, and `criterion_main!` supplies the benchmark entry point.

## Dependencies

Dependencies include Criterion, `builtins_test::float_bench`, `compiler_builtins::float::sub`, runtime system symbols, and inline x86_64/aarch64 subtraction assembly (`subss`, `subsd`, `fsub`).

## Integration Points

It is the `float_sub` bench target behind `walltime`. It uses the shared cfg and skip behavior for f128 and known platform issues.

## Risks

Subtraction has edge cases around signed zero, cancellation, NaN, and infinities. f128 target naming and availability need cfg accuracy. Inline assembly paths must not accidentally reverse operands.

## Test/Build Signals

Passing correctness checks before timing indicate reference agreement for generated inputs. Benchmark output provides wall-time comparison between compiler-builtins, system, and hardware instruction implementations where present.
