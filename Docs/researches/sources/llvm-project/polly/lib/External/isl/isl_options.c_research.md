# Research: sources/llvm-project/polly/lib/External/isl/isl_options.c

## Purpose
Defines ISL context options, command-line argument metadata, defaults, choice tables, and generated context accessor functions.

## Important APIs/Data Structures
Important data includes choice/flag tables for PIP context, GBR, closure, bounds, error behavior, schedule algorithm, Bernstein recursion, convex hull, hidden schedule-fuse compatibility, and AST separation bounds. The `ISL_ARGS_START/END` block enumerates options, defaults, help text, version callback, and generated parser metadata; `ISL_CTX_SET_*` and `ISL_CTX_GET_*` macros emit accessors.

Observed local symbols/macros: isl_arg_choice, ISL_SCHEDULE_FUSE_MAX, ISL_SCHEDULE_FUSE_MIN, set_fuse, print_version, struct isl_options, 0, print_version), isl_options.

## Control Flow
Control flow is mostly macro expansion. The only local callback, `set_fuse`, maps the hidden legacy schedule-fuse option to `schedule_serialize_sccs`; `print_version` prints `isl_version`. The generated parser initializes `struct isl_options`, parses user-provided options, and attaches them to `isl_ctx`.

## Dependencies
Direct includes or include-time dependencies visible in this file: stdio.h, stdlib.h, string.h, isl/ctx.h, isl_options_private.h, isl/ast_build.h, isl/schedule.h, isl/version.h.

## Integration Points
This file integrates `isl_options_private.h`, `isl/ctx.h`, AST build and schedule option constants, and ISL argument parsing macros. Downstream scheduling, AST generation, bound computation, and error handling read these values through generated context getters.

## Risks
Risks include changing defaults and silently altering optimizer/codegen behavior, mismatching choice-table values with private enum macros, and legacy hidden option behavior diverging from replacement options.

## Test/Build Signals
Build signal is successful expansion of all ISL argument macros. Tests should cover default context creation, command-line parsing of each choice/flag/bool/int/string option, version output, hidden schedule-fuse compatibility, and generated getters/setters.
