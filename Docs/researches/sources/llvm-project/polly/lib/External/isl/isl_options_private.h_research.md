# Research: sources/llvm-project/polly/lib/External/isl/isl_options_private.h

## Purpose
Defines the private `struct isl_options` layout and numeric constants backing ISL context options.

## Important APIs/Data Structures
The structure stores solver, closure, bound, error, Bernstein, PIP, convex hull, coalescing, scheduling, tiling, AST printing/building, stats, and max-operation settings. It also defines constants such as `ISL_CONTEXT_GBR`, `ISL_GBR_ALWAYS`, `ISL_CLOSURE_ISL`, Bernstein flags, and convex-hull modes.

Observed local symbols/macros: ISL_OPTIONS_PRIVATE_H, isl_options.

## Control Flow
There is no runtime flow. The header is the storage contract consumed by `isl_options.c` macro-generated parsers/accessors and by implementation code that reads context options.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl/options.h.

## Integration Points
It integrates with public `isl/options.h` and is included by `isl_options.c`. Other ISL subsystems rely on generated context accessors rather than direct field access where possible.

## Risks
Risks include ABI/layout drift with generated option metadata, inconsistent default values, and adding a field without adding parser/accessor support.

## Test/Build Signals
Build signal is successful compilation of `isl_options.c` and any context-option users. Tests should validate defaults and setter/getter round trips for fields represented in this struct.
