# Research: sources/make/src/warning.c

## Purpose
Implements GNU Make's configurable warning policy, combining defaults, `.WARNING` variable settings, and command-line `--warn` settings into the active `warnings[]` action table.

## Important APIs/Data Structures
Data structures are the global `enum warning_action warnings[wt_max]`, `struct warning_data` layers for defaults, `.WARNING`, and flags, and mapping tables from action/type enums to strings. Public APIs are `warn_init`, `decode_warn_actions`, `encode_warn_flag`, `warn_get_vardata`, and `warn_set_vardata`.

## Control Flow
Initialization clears all layers, sets defaults, then computes active warnings. Decoding tokenizes comma/blank-separated input, accepts global actions such as `ignore`, `warn`, or `error`, accepts per-warning forms like `undefined-var:error`, reports unknown names/actions as fatal for command-line input or nonfatal errors for makefile variable input, and recomputes precedence. Encoding emits a compact ` --warn` flag preserving command-line warning settings for recursive make propagation.

## Dependencies
Depends on `makeint.h`, `warning.h`, `variable.h`, Make token macros such as `NEXT_TOKEN` and `STOP_SET`, diagnostic macros `ONS`, and `variable_buffer_output`.

## Integration Points
Used wherever Make checks warning policy through `warning.h` macros, and by recursive invocation machinery that needs to encode command-line warning flags.

## Risks
Risks include precedence bugs between command-line and `.WARNING`, silently ignored makefile warning typos after diagnostic emission, maintaining enum/string map alignment, and handling empty `.WARNING` as a reset only for variable-sourced settings.

## Test/Build Signals
Test signals include command-line `--warn` parsing, `.WARNING` changes inside makefiles, recursive make flag propagation, defaults for `undefined-var` being ignored, and unknown action/name diagnostics differing between command-line and makefile contexts.
