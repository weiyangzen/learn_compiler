# Research: sources/uclibc-ng/libc/sysdeps/linux/i386/crti.S

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/i386/crti.S` provides the opening prologue fragments for ELF `.init` and `.fini` functions. It is scoped to the `i386` Linux ABI in this source set.

## Important APIs and Data Structures

Exported or local symbols found here include `_init`, `_fini`, `__get_pc_thunk_bx`.

## Control Flow

Startup/teardown control is linker-directed. `crt1` receives the initial process stack and transfers to `__uClibc_main`; `crti` contributes prologue instructions to `.init`/`.fini`; `crtn` contributes the matching epilogue and return sequence.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It is linked into program startup or finalization objects, so it connects the kernel/ELF entry contract, the dynamic linker, and `__uClibc_main` before user `main` runs.

## Risks

The risk is early-process fragility: stack alignment, GOT setup, register preservation, static PIE relocation, or `.init`/`.fini` framing errors can prevent every linked program from starting or finalizing.

## Test and Build Signals

Useful signals are cross-building uClibc for `i386`; linking and running a minimal dynamically and statically linked hello-world program.
