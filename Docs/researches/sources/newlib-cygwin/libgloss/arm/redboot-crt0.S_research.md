# Research: sources/newlib-cygwin/libgloss/arm/redboot-crt0.S

## Purpose
This is the ARM C runtime entry for RedBoot-hosted programs. It clears BSS, obtains memory top from RedBoot, sets the stack, runs constructors, calls `main`, and exits.

## Important APIs/Data Structures
It exports `_start` through the `SYM_NAME` macro. It references `__bss_start__`, `__bss_end__`, `__get_memtop`, `memset`, `atexit`, `_init`, `_fini`, `main`, and `exit`. A disabled block contains an assembly `__syscall` implementation, but the active syscall shim is in `redboot-syscalls.c`.

## Control Flow
Startup clears frame pointers, enables interrupts for debugging, computes the BSS range, and clears it with either an inline byte loop under `GCRT0` or `memset`. It calls `__get_memtop`, subtracts 32 bytes, and uses that as `sp`. If init/fini support is enabled, it registers `_fini` and calls `_init`. It then calls `main(0, NULL, NULL)` and repeatedly calls `exit` if it returns.

## Dependencies
It includes `arm.h` and relies on RedBoot syscall support for `__get_memtop`. It also depends on libc functions and linker-provided BSS symbols.

## Integration Points
This file pairs with `redboot-syscalls.c` and `syscall.h`. It is selected by RedBoot specs/linker configurations instead of generic semihosting or Linux startup.

## Risks
The stack is derived from RedBoot-reported memory top with only a small subtraction, so bad monitor data is fatal. It supplies no real argv/envp. Interrupt enabling and mode handling differ from generic `crt0.S`, so processor state assumptions matter.

## Test/Build Signals
Builds should cover ARM and Thumb interworking plus `GCRT0` and `__USES_INITFINI__` variants. RedBoot/emulator smoke tests should verify BSS clearing, `__get_memtop`, stack validity, and `main` execution.
