# Research: sources/newlib-cygwin/libgloss/rx/crtn.S

## Purpose
This file supplies the trailing RX `.init` and `.fini` section fragments that complete startup and termination sequences begun elsewhere.

## Important APIs/Data Structures
It emits code in `.init` to call `_rx_run_preinit_array` and `_rx_run_init_array`, then return, and defines `__rx_init_end`. In `.fini` it returns and defines `__rx_fini_end`.

## Control Flow
When linked after the matching startup fragment, `.init` runs preinit and init arrays before returning to `crt0.S`; `.fini` provides the return point after `crt0.S`'s `__rx_fini` calls `_rx_run_fini_array`.

## Dependencies
It depends on `_rx_run_preinit_array`, `_rx_run_init_array`, and the section-fragment ordering expected by the RX linker/startup files.

## Integration Points
It integrates with `crt0.S` and `exit.S` to make C/C++ constructor and destructor handling work for RX programs.

## Risks
If section ordering is wrong, init/fini code may return incorrectly or skip constructor/destructor arrays. The file is tiny but relies heavily on linker conventions.

## Test/Build Signals
Build signals are successful link with `crt0.o` and correct placement of `.init`/`.fini` fragments. Runtime checks should confirm constructors execute before `main` and destructors execute during exit.
