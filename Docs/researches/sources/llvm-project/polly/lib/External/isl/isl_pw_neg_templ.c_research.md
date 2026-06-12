# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_neg_templ.c

## Purpose
Negates every base expression in a piecewise object.

## Important APIs and Data Structures
Generates `PW_neg`, using the generic unary-operation infrastructure with the element-level `EL_neg` operation.

## Control Flow
The function delegates to the template unary operation helper so each piece's base expression is replaced by its negation while domains remain unchanged.

## Dependencies
Includes `isl_pw_macro.h`; depends on `isl_pw_un_op_templ.c` patterns and an element negation API. Local file signals: 18 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Provides arithmetic negation for concrete piecewise expression types.

## Risks
NaN, infinity, and unsigned-like element types must be handled by the element operation. Domain preservation must be exact.

## Test and Build Signals
Tests should negate empty, zero, positive, negative, and multi-piece objects and check double-negation equality.
