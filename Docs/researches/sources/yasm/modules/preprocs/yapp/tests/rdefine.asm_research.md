# Research: sources/yasm/modules/preprocs/yapp/tests/rdefine.asm

## Purpose
Tests recursive `%define` handling in YAPP.

## Important APIs/Data Structures
Defines `recursion` as `endless`, `endless` as `recursion`, and `recurse` as itself.

## Control Flow
The preprocessor expands normal tokens, detects or suppresses recursive expansion using the macro `expanding` flag, and emits output without infinite recursion.

## Dependencies
Depends on `YAPP_Macro.expanding`, `expand_macro`, and `expand_token_list` recursion checks.

## Integration Points
Run by `yapp_test.sh` and compared to `rdefine.pre`.

## Risks
Recursive define behavior can become an infinite loop or trigger an internal error if expansion flags are mishandled.

## Test/Build Signals
Expected `.pre` output plus successful process exit proves recursion control.
