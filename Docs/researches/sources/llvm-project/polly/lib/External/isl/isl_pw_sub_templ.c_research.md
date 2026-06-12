# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_sub_templ.c

## Purpose
Implements subtraction between two piecewise objects.

## Important APIs and Data Structures
Generates `PW_sub`, typically by negating the second operand and adding it to the first through generated arithmetic helpers.

## Control Flow
The function constructs the subtraction from existing unary negation and binary add behavior, letting shared-domain splitting and parameter alignment be handled by those helpers.

## Dependencies
Includes `isl_pw_macro.h`; depends on `PW_neg` and piecewise addition APIs from the active type. Local file signals: 17 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Provides arithmetic subtraction for concrete `isl_pw_*` types.

## Risks
All risks from addition apply: parameter alignment, overlapping pieces, and value-space compatibility. Ownership transfer of both operands must remain clear.

## Test and Build Signals
Tests should subtract identical objects, disjoint-domain objects, and objects with reordered parameters.
