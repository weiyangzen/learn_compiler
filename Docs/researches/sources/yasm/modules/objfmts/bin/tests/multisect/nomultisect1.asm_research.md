# Research: sources/yasm/modules/objfmts/bin/tests/multisect/nomultisect1.asm

## Purpose
Baseline fixture for default raw-binary multi-section ordering without explicit `org`.

## Important APIs/Data Structures
Uses `[map all]`, `.bss`, `.data`, `.text`, `resb`, and `times ... db`.

## Control Flow
Declares BSS reservation first, then data bytes, then text bytes. The order intentionally differs from typical output order expectations.

## Dependencies
Depends on the bin object format's default section placement and treatment of BSS as reserved rather than emitted initialized data.

## Integration Points
Run by the multisect shell harness as a successful fixture.

## Risks
Default ordering changes are easy to miss in source review because no explicit `follows` attribute is present.

## Test/Build Signals
Passing requires matching `nomultisect1.hex` and `nomultisect1.map`.
