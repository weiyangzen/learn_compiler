# Research: sources/llvm-project/polly/lib/External/isl/pip.c

## Purpose
Implements parametric integer programming solving over isl basic sets/maps, including tableau manipulation and recursive case splitting.

## Important APIs/Data Structures
- Visible entry points/functions/classes: `ISL_ARG_DEF`, `scan_one`, `check_solution`, `main`
- Visible data structures/types: `isl_arg_choice`, `isl_basic_set`, `isl_ctx`, `isl_options`, `isl_scan_callback`, `isl_scan_pip`, `isl_set`, `isl_vec`, `options`, `isl_lp_result`
- Preprocessor/configuration symbols: `FORMAT_SET`, `FORMAT_AFF`

## Control Flow
- Runtime behavior is organized around 4 visible function definitions. Local flow uses 5 `for` loops, 1 `while` loops, and 25 `if` tokens, indicating the main paths are validation/error checks around iterative constraint, schedule, printing, or pass-management operations.

## Dependencies
- Direct includes: `assert.h`, `string.h`, `isl_map_private.h`, `isl/aff.h`, `isl/set.h`, `isl_sample.h`, `isl_scan.h`, `isl_seq.h`, `isl_ilp_private.h`, `isl/printer.h`, `isl_point_private.h`, `isl_vec_private.h`, `isl/options.h`, `isl_config.h`
- Frequent local/external calls visible in this file: `assert`, `isl_basic_set_free`, `isl_basic_set_dim`, `isl_vec_free`, `isl_set_free`, `isl_basic_set_copy`, `isl_vec_alloc`, `isl_int_set_si`, `printf`, `strncasecmp`, `isl_basic_set_intersect`, `set_bounds`

## Integration Points
- Integrated into Polly through the vendored isl library. Public-facing behavior reaches Polly through isl APIs, while many files here are private implementation or generator templates.

## Risks
- Arithmetic is over exact integer/rational polyhedral state; sign, normalization, and emptiness mistakes can silently produce wrong geometry.

## Test/Build Signals
- Build signal is successful compilation of vendored isl within Polly; behavioral signal comes from isl/Polly tests that exercise the affected geometry, printing, schedule, or conversion path.

## Local Notes
- Source footprint: 432 lines in `pip.c`.
- Local comment signal: * Copyright 2008-2009 Katholieke Universiteit Leuven * * Use of this software is governed by the MIT license * * Written by Sven Verdoolaege, K.U.Leuven, Depart
- Local comment signal: The input of this program is the same as that of the "example" program * from the PipLib distribution, except that the "big parameter column" * should always be
- Local comment signal: If "context" has more parameters than "bset", then reinterpret * the last dimensions of "bset" as parameters.
