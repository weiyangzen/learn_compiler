# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/jmpbuf-unwind.h

## Purpose
Defines or implements NDS32 Linux non-local jump state handling for `setjmp`, `_setjmp`, `sigsetjmp`, `and longjmp` integration.

## Important APIs/Data Structures
The important surface includes macros/constants `_JMPBUF_UNWINDS(jmpbuf`, `address)`, `_JMPBUF_CFA_UNWINDS_ADJ(_jmpbuf`, `_context`, `_adj)`, `_JMPBUF_UNWINDS_ADJ(_jmpbuf`, `_address`, `_adj); entry points or functions __attribute__`.

## Control Flow
Consumers include this header, then preprocessor guards expose architecture constants, typedefs, structs, and inline macros without runtime control flow. It is reached through `<setjmp.h>`, `<jmpbuf-offsets.h>`, `<stdint.h>`, `<unwind.h>`, `<sysdep.h>`.

## Dependencies
direct includes `<setjmp.h>`, `<jmpbuf-offsets.h>`, `<stdint.h>`, `<unwind.h>`, `<sysdep.h>; the nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated into libc symbol resolution through `__attribute__`, with weak or hidden aliases controlling public versus internal names where present.

## Risks
ABI drift against Linux kernel headers or compiler target definitions can change structure layout, constants, or register naming visible to applications.

## Test/Build Signals
Signals include header self-inclusion through the owning public header, cross-compile tests that inspect sizes/constants, and ABI comparison against the target Linux headers.
