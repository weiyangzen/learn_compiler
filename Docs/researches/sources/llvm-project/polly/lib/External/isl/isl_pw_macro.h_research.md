# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_macro.h

## Purpose
Defines the macro vocabulary used by the piecewise template family.

## Important APIs and Data Structures
`EL` expands to `isl_<BASE>`, `FN(TYPE,NAME)` concatenates type and function names, and `S(TYPE,NAME)` concatenates structure names. These macros are the naming contract for every `isl_pw_*_templ.c` file.

## Control Flow
Including files define `BASE` and often `PW`; this header derives element and function identifiers that the rest of the template body expands into concrete symbols.

## Dependencies
Has no external includes; it depends entirely on macro definitions provided by includers. Local file signals: 9 lines; includes none declared directly; defines `xCAT`, `CAT`, `EL`, `xFN`, `FN`, `xS`, `S`.

## Integration Points
Central to all piecewise templates in this group, including add, scale, pullback, hashing, printing, and union optimization.

## Risks
Macro pollution and missing undefines can cascade into unrelated template inclusions. A small naming change breaks many generated APIs.

## Test and Build Signals
Build success across all template instantiations is the signal. Preprocessor-expanded output is useful when diagnosing symbol-name regressions.
