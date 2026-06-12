# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_add_constant_val_templ.c

## Purpose
Specializes piecewise add-constant support for a single `isl_val`.

## Important APIs and Data Structures
Defines `VAL_BASE` as `val` and includes the generic add-constant template, producing `PW_add_constant_val`.

## Control Flow
Delegates to the shared template after choosing the scalar value type.

## Dependencies
Depends on `isl_pw_add_constant_templ.c` and the including piecewise instantiation. Local file signals: 14 lines; includes `isl_pw_add_constant_templ.c`; defines `VAL_BASE`.

## Integration Points
Provides the scalar constant-add API for concrete `isl_pw_*` types.

## Risks
The wrapper has little logic, but it inherits ownership and NaN/infinity behavior from `isl_val` and the underlying element add operation.

## Test and Build Signals
Build success proves the specialization is wired. Tests should add zero, positive, negative, and non-finite values where the concrete type permits them.
