# Research: sources/yasm/modules/preprocs/yapp/tests/define.asm

## Purpose
Tests basic YAPP `%define` insertion and expansion.

## Important APIs/Data Structures
Defines `foo` as `5`, `bar` as `baz`, uses `foo+bar`, and then defines `baz`.

## Control Flow
The active instruction is processed after `foo` and `bar` are defined but before `baz`, validating the current macro expansion behavior for unresolved chained identifiers.

## Dependencies
Depends on YAPP tokenization, `yapp_define_insert`, and identifier lookup in `yapp_preproc_input`.

## Integration Points
Run by the YAPP shell harness and compared with `define.pre`.

## Risks
Changing recursive or deferred expansion semantics can alter this expected output.

## Test/Build Signals
The `.pre` comparison validates plain `%define` behavior.
