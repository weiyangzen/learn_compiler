# Research: sources/newlib-cygwin/libgloss/riscv/crt0.S

## Purpose
RISC-V process entry point that clears BSS, optionally registers destructors, calls `main`, and exits through `_exit`.

## Important APIs/Data Structures
Exports `_start`; references `__bss_start`, `_end`, `atexit`, `__libc_fini_array`, `__libc_init_array`, `main`, and `_exit`. It has PIC/non-PIC address-loading paths.

## Control Flow
Startup zeros BSS, weakly registers libc finalization with `atexit` when available, runs init arrays, calls `main(argc, argv, envp)` according to the startup convention, and passes the return value to `_exit`.

## Dependencies
Depends on linker script symbols, RISC-V ABI register conventions, libc init/fini array support, and a target `_exit`.

## Integration Points
Installed as RISC-V `crt0.o` and used by normal, simulator, and semihosting specs.

## Risks
Address-loading differences between PIC and non-PIC builds can break early startup if linker relaxation or symbols are wrong. Missing `_exit` leaves returned `main` values unresolved.

## Test/Build Signals
Successful `crt0.o` assembly/link and programs with globals/constructors reaching `main` validate it.
