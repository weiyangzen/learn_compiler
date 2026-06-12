# Research: sources/uclibc-ng/libc/sysdeps/linux/or1k/jmpbuf-offsets.h

## Purpose
Defines or implements OpenRISC 1000 Linux non-local jump state handling for `setjmp`, `_setjmp`, `sigsetjmp`, `and longjmp` integration.

## Important APIs/Data Structures
The important surface includes macros/constants `JB_SP`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<features.h>`.

## Dependencies
direct includes `<features.h>`; the `or1k` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated by inclusion from nearby architecture sources or by the architecture object list in the build system.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
