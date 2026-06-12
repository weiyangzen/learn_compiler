# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_eval.c

## Purpose
Evaluates a piecewise object at an `isl_point`, returning an `isl_val` for the unique matching piece or NaN when no piece matches.

## Important APIs and Data Structures
Defines `PW_eval_void` and public `PW_eval`. Uses `isl_point`, `isl_val`, parameter alignment templates, and generated `PW`/`EL` APIs.

## Control Flow
The public function aligns parameters between the point and piecewise object, scans the pieces, checks whether the point belongs to a piece domain, and evaluates the corresponding base expression. The void path handles the no-matching-piece case.

## Dependencies
Includes `isl/val.h`, private space/point headers, `isl_pw_macro.h`, and `isl_align_params_templ.c` for point/object alignment. Local file signals: 102 lines; includes `isl/val.h`, `isl_space_private.h`, `isl_point_private.h`, `isl_pw_macro.h`, `isl_align_params_templ.c`; defines `SUFFIX`, `ARG1`, `ARG2`.

## Integration Points
Provides scalar evaluation for concrete piecewise expression types and connects point containment to element evaluation.

## Risks
Ambiguous overlapping pieces can make evaluation order significant. Parameter alignment and point ownership are common sources of subtle bugs.

## Test and Build Signals
Tests should evaluate inside a piece, outside all pieces, on boundaries, and with differently ordered parameters. Compilation validates the alignment-template instantiation.
