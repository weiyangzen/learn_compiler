# Research: sources/yasm/libyasm/tests/duplabel-err.asm

## Purpose

`duplabel-err.asm` is a negative test for repeated label definitions emitted from macro expansion.

## Important APIs/Data Structures

It defines `%macro TESTMAC 0` with a local-looking ordinary label `label:` and several instructions, then invokes the macro multiple times around byte data.

## Control Flow

The first macro invocation defines `label`; later invocations attempt to define the same label again. The symbol table should diagnose duplicate definitions and preserve useful source/macro line context.

## Dependencies

The fixture depends on macro preprocessing, parser label definition, symbol redefinition checks in `symrec.c`, and error/warning comparison.

## Integration Points

It runs through `libyasm_test.sh` with an expected `.errwarn` output.

## Risks

Macro expansion can obscure line origins; regressions may either miss the duplicate or report confusing locations.

## Test and Build Signals

The expected signal is deterministic duplicate-label diagnostics and non-success assembly status.
