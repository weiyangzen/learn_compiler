# Research: sources/nasm/travis/test/warnstack.asm

## Purpose
This fixture tests NASM's warning stack directives and user-warning enable/disable behavior.

## Important APIs/Data Structures
It uses `%warning`, `[warning push]`, `[warning -user]`, and `[warning pop]`. Comments indicate one pop should itself warn while resetting state.

## Control Flow
The file emits a good warning, pushes warning state, disables user warnings, emits suppressed bad warnings, pops state, and repeats to test stack restoration and underflow/reset behavior.

## Dependencies
It depends on NASM's warning directive parser, warning category `user`, warning-stack state machine, and warning diagnostics.

## Integration Points
The paired JSON assembles the file with `-w+unknown-warning` and compares both binary output and `warnstack.stderr`.

## Risks
The warning stack can leak state across push/pop operations. Diagnostic category names and underflow behavior are part of the test surface.

## Test/Build Signals
Expected output includes `warnstack.bin` and stderr containing only the intended warnings.
