# Research: sources/yasm/modules/objfmts/bin/tests/multisect/multisect2.asm

## Purpose
Tests default ordering and address calculations for `.bss`, `.data`, and `.text` under `org 100h`.

## Important APIs/Data Structures
Uses `org`, `[map all]`, `section`, `resb`, `db`, labels, `mov`, `call`, `ret`, local labels, and DOS interrupt output.

## Control Flow
Declares BSS buffer first, data message second, then text code that prints the addresses of `msg` and `buffer` through a local `showax` routine.

## Dependencies
Depends on raw-binary section ordering, BSS reservation semantics, and x86 16-bit instruction encoding.

## Integration Points
Validated by `bin_multi_test.sh`; map output is important because the program itself is address-observation oriented.

## Risks
The commented `follows=.data` indicates historical sensitivity around BSS placement. Changes in implicit ordering can alter printed addresses and golden bytes.

## Test/Build Signals
Passing requires matching `multisect2.hex` and `multisect2.map`.
