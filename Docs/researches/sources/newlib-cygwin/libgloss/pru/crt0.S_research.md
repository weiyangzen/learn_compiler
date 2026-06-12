# Research: sources/newlib-cygwin/libgloss/pru/crt0.S

## Purpose
Full PRU startup that initializes C/C++ constructor arrays, calls `main`, runs destructors, and halts.

## Important APIs/Data Structures
Exports `_start` and `__dso_handle`; imports `main`, `_do_global_dtors`, and linker symbols for `__init_array_start`/`__init_array_end`.

## Control Flow
Startup walks the init-array function pointers, calls each constructor, invokes `main`, calls `_do_global_dtors`, and halts after program completion.

## Dependencies
Depends on linker-provided init/fini array boundaries and the PRU calling convention.

## Integration Points
Installed as `crt0.o` and used by normal PRU libgloss-linked applications.

## Risks
Incorrect array bounds or pointer width assumptions can skip constructors or branch into invalid memory.

## Test/Build Signals
Assembly/link success plus C++ constructor/destructor smoke tests on PRU are the useful signals.
