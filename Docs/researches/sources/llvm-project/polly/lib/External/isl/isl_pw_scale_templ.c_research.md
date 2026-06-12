# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_scale_templ.c

## Purpose
Scales every base expression in a piecewise object by an `isl_int` factor.

## Important APIs and Data Structures
Generates `PW_scale`, using copy-on-write and element-level `EL_scale` over each piece.

## Control Flow
The function duplicates or takes each base expression, applies the integer scale, and restores it to the same piece domain.

## Dependencies
Includes `isl_pw_macro.h`; depends on `isl_int` value handling and generated piecewise accessors. Local file signals: 43 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Provides low-level integer scaling for concrete piecewise arithmetic, complementing value-based scaling in the main template.

## Risks
Scaling by zero can collapse expressions but should not alter domains. Large integers rely on `isl_int` ownership and initialization conventions from callers.

## Test and Build Signals
Tests should cover scale by zero, one, negative one, and larger coefficients over multiple pieces.
