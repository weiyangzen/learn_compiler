# Research: sources/yasm/modules/objfmts/bin/tests/multisect/initbss.asm

## Purpose
Tests diagnostics for initialized contents in raw-binary no-bits style sections.

## Important APIs/Data Structures
Uses `section .bss`, an instruction `mov ax, 5`, then `section foo nobits` with `db 5`.

## Control Flow
Assembly enters `.bss` and emits real code, then enters an explicit `nobits` section and emits initialized data.

## Dependencies
Depends on bin object-format section type handling and warning/error policy for content inside BSS or `nobits` sections.

## Integration Points
Run by `bin_multi_test.sh`; it has expected object, map, and diagnostics sidecars.

## Risks
Changing whether initialized BSS is warned, zeroed, rejected, or emitted can alter both bytes and diagnostics.

## Test/Build Signals
Passing requires the produced hex, map, and `initbss.errwarn` output to match.
