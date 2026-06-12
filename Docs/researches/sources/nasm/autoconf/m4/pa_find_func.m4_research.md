# Research: sources/nasm/autoconf/m4/pa_find_func.m4

## Purpose
Finds the first available function or intrinsic from a list of `PA_HAVE_FUNC` descriptions.

## Important APIs/data structures
Defines helper `_PA_FIND_FUNC` and public `PA_FIND_FUNC(func_description ...)`.

## Control flow
Sets `pa_find_func_found=no`, iterates candidate function descriptions, calls `PA_HAVE_FUNC` while none has been found, and copies each candidate's cache result into the found marker.

## Dependencies
Depends on `PA_HAVE_FUNC`.

## Integration points
Used by endian and bit-operation probes to choose from builtins, libc functions, or platform intrinsics.

## Risks
A false positive early candidate prevents later better candidates from being checked.

## Test/build signals
Config logs should show checks until the first yes result, and generated feature macros should match selected helper availability.
