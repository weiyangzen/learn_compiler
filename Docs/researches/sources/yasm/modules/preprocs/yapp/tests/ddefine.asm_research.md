# Research: sources/yasm/modules/preprocs/yapp/tests/ddefine.asm

## Purpose
Tests delayed or chained `%define` expansion in YAPP.

## Important APIs/Data Structures
Defines `foo`, `bar`, `baz`, and `bzzt`, then uses `foo+bar` and `baz+bar` in instructions.

## Control Flow
The first instruction expands known defines while `bar` initially points to a later `baz`. After additional definitions, the second instruction tests chained expansion through `baz` and `bzzt`.

## Dependencies
Depends on YAPP macro table lookup, define insertion, and recursive define expansion protection.

## Integration Points
Run by `yapp_test.sh` and compared to `ddefine.pre`.

## Risks
Define expansion order and recursion handling can change final output. Placeholder handling for parameterized defines must not interfere with plain defines.

## Test/Build Signals
Expected `.pre` output confirms chained defines expand as intended.
