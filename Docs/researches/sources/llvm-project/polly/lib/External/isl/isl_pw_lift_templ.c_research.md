# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_lift_templ.c

## Purpose
Iterates over a lifted representation of each piece, exposing piece domains that include local-div dimensions.

## Important APIs and Data Structures
Defines internal `foreach_lifted_subset` and public `PW_foreach_lifted_piece`. It works with `isl_set`, `isl_union_set`, callbacks, and generated piece accessors.

## Control Flow
For each piece, the implementation lifts the domain, intersects or packages it with the associated base expression, and invokes the caller callback with the lifted subset and expression.

## Dependencies
Includes `isl_pw_macro.h`; relies on set lifting and per-piece traversal from the active piecewise implementation. Local file signals: 77 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Used by clients that need to inspect local divisions explicitly rather than through compressed piece domains.

## Risks
Callback ownership is delicate: lifted sets and base expressions are transferred to callback paths. Local-div semantics can change if lifting is skipped for some pieces.

## Test and Build Signals
Tests should use piecewise objects with and without local divisions and verify callback count, transferred data, and early-abort behavior.
