# Research: sources/valgrind/none/tests/s390x/dfp_utils.h

## Purpose
This header provides shared types and printing helpers for the s390x decimal floating point tests. It lets tests construct decimal floating point bit patterns and print the raw in-memory bytes of decimal values deterministically.

## Important APIs/Data Structures
`reg_d32`, `reg_d64`, and `reg_d128` alias C floating types used in floating-point registers. `pun_d32`, `pun_d64`, and `pun_d128` are unions for moving between raw integer encodings and decimal floating values. `DFP_VAL_PRINT(op, type)` prints the byte representation of a value as two-digit hexadecimal bytes.

## Control Flow
The header has no runtime control flow by itself. Including tests instantiate constants with raw integer fields, pass `.f` into inline assembly, then use `DFP_VAL_PRINT` to report results.

## Dependencies
It depends on `<stddef.h>` and `<stdio.h>`. It assumes the target compiler maps `float`, `double`, and `long double` appropriately for the s390x DFP instructions used by the tests.

## Integration Points
All listed DFP tests include this header, so its union layout and print macro define the common output format for arithmetic, comparison, conversion, extension, and data-class tests.

## Risks
The print macro exposes host byte order, so expected outputs are target-specific. `long double` representation and compiler DFP support must align with the instruction tests. The macro evaluates its operand through a temporary union and is intended for simple value expressions.

## Test/Build Signals
Compilation of DFP tests confirms the type aliases and unions are accepted. Runtime signal is consistent hexadecimal byte output across all DFP test programs.
