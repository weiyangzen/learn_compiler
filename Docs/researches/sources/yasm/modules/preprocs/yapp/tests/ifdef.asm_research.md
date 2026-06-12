# Research: sources/yasm/modules/preprocs/yapp/tests/ifdef.asm

## Purpose
Tests YAPP `%ifdef` branch emission before and after defining a symbol.

## Important APIs/Data Structures
Uses `%ifdef foo`, `%ifdef bar`, `%define foo 5`, and repeated conditional blocks.

## Control Flow
Initial `foo` and `bar` checks should not emit body lines. After defining `foo`, only the `foo` branch should emit.

## Dependencies
Depends on `push_if`, `pop_if`, `current_output`, and `yapp_defined` in the YAPP preprocessor.

## Integration Points
Run by `yapp_test.sh` and compared to `ifdef.pre`.

## Risks
Conditional nesting state is global and stack-based; bugs can leak no-output state or emit blocked branches.

## Test/Build Signals
Expected `.pre` output validates conditional output gating.
