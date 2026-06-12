# Research: sources/make/src/warning.h

## Purpose
Declares warning categories, warning actions, access macros, and the `warning` emission macro for GNU Make's configurable warning subsystem.

## Important APIs/Data Structures
Defines `enum warning_type` (`wt_circular_dep`, `wt_invalid_ref`, `wt_invalid_var`, `wt_undefined_var`), `enum warning_action` (`w_unset`, `w_ignore`, `w_warn`, `w_error`), `struct warning_data`, external `warnings[]`, query/set macros, subsystem functions, and `warning(_t,_f,_m)` for conditional diagnostic emission.

## Control Flow
Callers ask `warn_check`, `warn_ignored`, `warn_warned`, or `warn_error` before doing work, or use `warning` to duplicate a message, escalate to `fatal` on error policy, otherwise emit a `warning:` diagnostic. State is initialized and updated in `warning.c`.

## Dependencies
Depends on Make core types such as `floc`, `fatal`, `error`, `_`, `xstrdup`, and `free`, plus the implementation in `warning.c`.

## Integration Points
Included by code paths that need warning policy checks, and forms the ABI between parser/evaluator logic and the warning configuration implementation.

## Risks
Risks include macro side effects if callers pass expressions with hidden costs, enum-order dependency in the implementation maps, and the comment typo in `warn_set` being documentation-only but easy to propagate.

## Test/Build Signals
Build signals are compile-time inclusion by warning users. Runtime signals come from tests that assert ignored, warned, and fatal warning behavior for each warning category.
