# Research: sources/uclibc-ng/libc/sysdeps/linux/nds32/Makefile.arch

## Purpose
Build glue for the NDS32 Linux uClibc sysdeps directory, selecting architecture-specific objects and installation behavior.

## Important APIs/Data Structures
The file has no exported C declarations; its important surface is the build or assembler behavior encoded in the file body.

## Control Flow
Make evaluates these assignments/includes in order: `CSRC-y := brk.c prctl.c mremap.c`; `SSRC-y := setjmp.S __longjmp.S bsd-setjmp.S bsd-_setjmp.S clone.S vfork.S sysdep.S`; `CSRC-$(UCLIBC_HAS_CONTEXT_FUNCS) += makecontext.c swapcontext.c`; `SSRC-$(UCLIBC_HAS_CONTEXT_FUNCS) += getcontext.S setcontext.S`. It participates when the top-level uClibc build descends into this architecture sysdeps directory.

## Dependencies
the `nds32` Linux kernel ABI and compiler predefined macros for that target.

## Integration Points
Integrated by the uClibc build when `TARGET_ARCH` selects `nds32`, contributing object lists or install rules for this sysdeps subtree.

## Risks
Build changes here can include or exclude architecture startup/syscall objects without direct C compiler diagnostics.

## Test/Build Signals
Signals come from a target-architecture uClibc configure/build, object list inspection, and install-tree checks for the selected headers and startup files.
