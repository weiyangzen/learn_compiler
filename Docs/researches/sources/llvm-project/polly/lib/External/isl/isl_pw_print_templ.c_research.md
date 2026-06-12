# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_print_templ.c

## Purpose
Prints piecewise objects for a concrete `BASE` in ISL syntax.

## Important APIs and Data Structures
Defines `print_empty_body_pw_<BASE>`, `print_body_pw_<BASE>`, and `print_pw_<BASE>_isl`. It uses `isl_printer`, `isl_set`, the concrete `isl_pw_<BASE>`, and element printers.

## Control Flow
The empty-body helper prints a default empty representation. The body printer emits each piece as expression plus domain guard. The outer printer selects the ISL output format and wraps the body appropriately.

## Dependencies
Relies on `isl_printer` APIs and the active piecewise data layout; uses macro-generated names rather than including `isl_pw_macro.h` directly. Local file signals: 80 lines; includes none declared directly; defines `EL`, `PW`.

## Integration Points
Hooks concrete piecewise types into the public printer and dump paths implemented by `isl_printer.c`.

## Risks
Formatting must remain parseable by the matching readers. Empty and multi-piece formatting are easy places to introduce syntax drift.

## Test and Build Signals
Round-trip print/read tests and format-specific golden outputs are the strongest signals. Build success validates macro instantiation.
