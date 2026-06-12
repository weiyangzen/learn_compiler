# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_pullback_templ.c

## Purpose
Implements pullback of a piecewise object through `isl_multi_aff` and `isl_pw_multi_aff` transformations.

## Important APIs and Data Structures
Generates `PW_pullback_multi_aff`, `PW_pullback_pw_multi_aff_aligned`, and `PW_pullback_pw_multi_aff`, with alignment templates for both argument types.

## Control Flow
The multi-aff path aligns parameters, transforms the piecewise domain, and pulls each base expression back. The pw-multi-aff path aligns parameters, splits or intersects domains as needed for the piecewise transformation, and delegates to the aligned helper.

## Dependencies
Includes `isl_pw_macro.h` and two instantiations of `isl_align_params_templ.c`; depends on multi-aff, pw-multi-aff, set, and element pullback APIs. Local file signals: 125 lines; includes `isl_pw_macro.h`, `isl_align_params_templ.c`; defines `SUFFIX`, `ARG1`, `ARG2`.

## Integration Points
Used by composition and schedule transformations where expressions need to be expressed over a transformed domain.

## Risks
Parameter alignment and piece splitting are the high-risk areas. A transformation with overlapping pieces can multiply output pieces and stress ownership/error paths.

## Test and Build Signals
Tests should pull back through identity, projection, and genuinely piecewise maps, including parameter-reordered inputs.
