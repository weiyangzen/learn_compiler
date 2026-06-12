# Research: sources/llvm-project/polly/lib/External/isl/isl_union_macro.h

## Purpose
This header provides token-pasting macros used by union templates to derive concrete part, union, function, and struct names from a base macro.

## Important APIs/Data Structures
The header defines `CAT`, `FN`, and `S` helpers and maps `PART` to `isl_<BASE>` and `UNION` to `isl_union_<BASE>`. `S(TYPE,NAME)` generates struct tags such as `struct isl_union_pw_aff_eval_data`.

## Control Flow
There is no runtime control flow. The file is entirely preprocessor setup for C template includes.

## Dependencies
The including source must define `BASE` before including this header. Templates that include it rely on the resulting `PART`, `UNION`, `FN`, and `S` macros being available.

## Integration Points
Files such as `isl_union_eval.c` use this header to instantiate code for different union expression families without hand-writing each concrete name.

## Risks
Macro state is global within a translation unit. If `BASE` is missing or stale, generated names will be wrong. The header undefines and redefines only `PART` and `UNION`, so includers must manage broader macro hygiene.

## Test/Build Signals
The signal is preprocessing/compilation success of templates that include this header. Runtime behavior belongs to the instantiated template code.
