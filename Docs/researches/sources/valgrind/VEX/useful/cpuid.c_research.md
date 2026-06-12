# Research: sources/valgrind/VEX/useful/cpuid.c

## Purpose

`cpuid.c` is a small x86 diagnostic utility that enumerates CPUID leaves and prints raw register results. It is useful for comparing native CPUID behavior with VEX or Valgrind emulation expectations.

## Important APIs and Data Structures

- Local typedefs define `UInt` and `ULong`; only `UInt` is used.
- `cpuid(UInt* eax, UInt* ebx, UInt* ecx, UInt* edx, UInt index, UInt ecx_in)` runs inline `cpuid`, stores the four output registers, and prints the input leaf/subleaf and output values.
- `main()` probes the base CPUID range, selected subleaf-heavy leaves, the extended range, and two invalid leaves.

## Control Flow

`main()` calls leaf 0 to discover `maxidx`, then iterates through base leaves up to `maxidx + 5`. Leaves 4, 7, 0xB, and 0xD are given subleaf loops through subleaf 9. It then calls leaf `0x80000000` for `maxextidx`, iterates extended leaves through `maxextidx + 5`, and finally probes invalid leaf values.

## Dependencies

The program depends on GCC-style inline assembly, the x86 `cpuid` instruction, and `<stdio.h>`. It is not portable to non-x86 targets or compilers without compatible asm constraints.

## Integration Points

This file sits under `VEX/useful`, not the library proper. Its output can be used when validating x86 CPUID modeling, feature masks, or differences between native and virtualized execution under Valgrind.

## Risks

The `cpuid` asm clobber set is minimal and assumes compiler/platform conventions tolerate explicit `ebx` output, which can be delicate for position-independent 32-bit code. Iterating past reported maximum leaves intentionally exercises invalid behavior and may vary by CPU or hypervisor. Subleaf selection is hardcoded and incomplete for newer leaves.

## Test and Build Signals

Build with an x86-capable GCC or Clang configuration. Runtime signals are formatted lines of eight-digit hex input/output values, successful completion after invalid probes, and plausible vendor/range data from leaves 0 and `0x80000000`.
