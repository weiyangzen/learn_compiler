# Research: sources/llvm-project/polly/lib/External/isl/isl_project_out_all_params_templ.c

## Purpose
Template helper that projects all parameter dimensions out of a generic `TYPE` object.

## Important APIs and Data Structures
Defines `TYPE_project_out_all_params` through `FN(TYPE,project_out_all_params)`. It depends on the including instantiation to define `TYPE` and provide `TYPE_dim` and `TYPE_project_out`.

## Control Flow
The function queries the number of `isl_dim_param` dimensions and calls the type-specific `project_out` over the full parameter range starting at zero.

## Dependencies
Uses only the macro-generated function names from `xFN`/`FN` and the ISL dimension enum visible to the includer. Local file signals: 22 lines; includes none declared directly; defines `xFN`, `FN`.

## Integration Points
Included by concrete ISL object implementations that share the same parameter-projection pattern.

## Risks
The template assumes the instantiated type supports parameter dimensions and projection with compatible ownership. Incorrect `TYPE` macro setup yields bad symbol names or compile failures.

## Test and Build Signals
Build signals are template instantiation success and callers that remove all parameters. Runtime checks should verify that non-parameter dimensions and tuple metadata survive the projection.
