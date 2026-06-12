# Research: sources/newlib-cygwin/libgloss/arm/crt0.S

## Purpose
This is the main ARM bare-metal C runtime entry file for libgloss. It provides `_start` and `_mainCRTStartup`, initializes stacks, clears `.bss`, optionally talks to semihosting monitors, runs init/fini hooks, calls `main`, and exits through `exit`.

## Important APIs/Data Structures
The exported entry symbols are `_start`, `_mainCRTStartup`, and weak `_stack_init`. It also references linker symbols such as `__stack`, `__bss_start__`, `__bss_end__`, `__end__`, and weak hook symbols `hardware_init_hook` and `software_init_hook`. RDI semihosting mode defines workspace words `HeapBase`, `HeapLimit`, `__stack_base__`, `StackLimit`, `CommandLine`, and `AngelSWIArgs`.

## Control Flow
Startup optionally calls `_rdimon_hw_init_hook`, obtains stack/heap data from RDP or RDI monitors or falls back to `__stack`/fixed RAM, then invokes `_stack_init`. `_stack_init` sets per-mode stacks and stack-limit registers for non-M-profile cores while avoiding user/hypervisor mode hazards. The main path clears `.bss` via `memset`, optionally calls hardware/software init hooks, initializes monitor handles and parses command-line arguments when semihosting is enabled, registers `_fini` with `atexit`, calls `_init`, then calls `main(argc, argv)` and finally `exit`.

## Dependencies
It depends on `newlib.h`, `arm.h`, and `swi.h` for ABI, mode bits, and monitor SWI constants. Runtime dependencies include `memset`, `initialise_monitor_handles`, `atexit`, `_init`, `_fini`, `main`, and `exit`, plus semihosting SWI support when monitor macros are selected.

## Integration Points
Linker scripts must provide the BSS and stack symbols. Applications may override weak hooks or `__stack`. This file is selected by ARM libgloss specs/linker flows for standalone, RDP, or RDI monitor environments.

## Risks
Stack layout is architecture- and privilege-sensitive; entering in secure, user, or hypervisor modes may skip parts of mode stack setup. Semihosting command-line parsing mutates the command buffer and assumes bounded monitor-provided data. Incorrect linker symbols can clear the wrong memory or place the stack into invalid RAM.

## Test/Build Signals
Build coverage should assemble this file for ARM, Thumb, Thumb-1, and monitor variants. Link smoke tests should confirm `_start`, `.bss` clearing, init/fini calls, weak hook behavior, and `main` handoff under representative linker scripts.
