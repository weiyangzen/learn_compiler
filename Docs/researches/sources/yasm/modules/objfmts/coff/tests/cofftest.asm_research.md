# Research: sources/yasm/modules/objfmts/coff/tests/cofftest.asm

## Purpose
Comprehensive COFF assembly fixture for global/local symbols, text/data/BSS sections, COMMON symbols, external references, PC-relative calls, and cross-section relocations.

## Important APIs/Data Structures
Uses `[BITS 32]`, `[GLOBAL]`, `[EXTERN]`, `[COMMON]`, `[SECTION .text/.data/.bss]`, labels, local labels, `dd`, `db`, and `resd`.

## Control Flow
Defines `_lrotate`, which rotates a value in a loop, and `_greet`, which updates data and calls external `_printf`. Data section stores strings and pointers; BSS reserves globals and locals.

## Dependencies
Depends on x86 encoding and COFF relocation/symbol table output for globals, locals, external symbols, COMMON symbols, section-relative references, and PC-relative call relocations.

## Integration Points
Assembled by `coff_test.sh`; also documented as linkable with `cofftest.c` under DJGPP-style toolchains.

## Risks
This fixture is relocation-heavy. A change in symbol visibility, local label handling, or COMMON size encoding can produce an object that assembles but fails link/runtime behavior.

## Test/Build Signals
The direct regression signal is matching `cofftest.hex`. The paired C file provides an intended runtime validation story.
