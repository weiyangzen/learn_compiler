# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/crt1.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/crt1.S` is the ELF process entry object that receives kernel startup state and calls `__uClibc_main`. It is scoped to the `ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `_start`, `__data_start. Important macros include __ASSEMBLY__. Build variables and targets include data_start = __data_start`.

## Control Flow

Startup/teardown control is linker-directed. `crt1` receives the initial process stack and transfers to `__uClibc_main`; `crti` contributes prologue instructions to `.init`/`.fini`; `crtn` contributes the matching epilogue and return sequence.

## Dependencies

Direct dependencies visible in the file are `#include "sysdep.h"`, `#include <asm/unistd.h>`, `#include <asm/fpu.h>`. It also depends on the architecture ABI, compiler assembler syntax, and the surrounding uClibc visibility/syscall conventions.

## Integration Points

It is linked into program startup or finalization objects, so it connects the kernel/ELF entry contract, the dynamic linker, and `__uClibc_main` before user `main` runs.

## Risks

The risk is early-process fragility: stack alignment, GOT setup, register preservation, static PIE relocation, or `.init`/`.fini` framing errors can prevent every linked program from starting or finalizing.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64`; linking and running a minimal dynamically and statically linked hello-world program.
