# Research: sources/yasm/modules/preprocs/yapp/tests/raw.asm

## Purpose
Provides a minimal raw YAPP fixture and include target.

## Important APIs/Data Structures
Contains one instruction-like line: `mov ax, raw`.

## Control Flow
YAPP should pass the line through with only normal tokenization and line-directive behavior.

## Dependencies
Depends on basic token append and output draining in `yapp_preproc_input`.

## Integration Points
Run directly by `yapp_test.sh` and referenced by YAPP include fixtures.

## Risks
Because it is simple, failures usually indicate broad YAPP token streaming regressions rather than fixture-specific issues.

## Test/Build Signals
Expected `raw.pre` confirms pass-through behavior.
