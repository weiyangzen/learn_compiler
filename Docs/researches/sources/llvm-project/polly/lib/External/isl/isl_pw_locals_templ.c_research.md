# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_locals_templ.c

## Purpose
Detects whether any piece domain of a piecewise object involves local variables.

## Important APIs and Data Structures
Defines helper `PW_piece_no_local` and public `PW_involves_locals` using `isl_set_involves_locals` through piece traversal.

## Control Flow
The public function checks every piece and returns true as soon as a piece domain contains locals; otherwise it reports false for all-local-free objects.

## Dependencies
Includes `isl_pw_macro.h`; depends on set local-dimension queries and the generated `PW_every_piece` callback pattern. Local file signals: 36 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Provides a lightweight predicate for callers deciding whether simplification, printing, or code generation must account for existential locals.

## Risks
It only checks piece domains as implemented here; callers must know whether base expressions can carry local state independently.

## Test and Build Signals
Runtime tests should include empty objects, local-free domains, and domains with existentially quantified divisions.
