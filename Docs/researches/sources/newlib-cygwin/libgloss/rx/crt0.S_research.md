# Research: sources/newlib-cygwin/libgloss/rx/crt0.S

## Purpose
This is the primary RX C runtime entry file. It initializes machine state and memory, runs initialization hooks, calls `main`, and terminates through `_exit`.

## Important APIs/Data Structures
It exports `_start`, `__rx_init`, `__rx_fini`, `_rx_run_preinit_array`, `_rx_run_init_array`, `_rx_run_fini_array`, weak data anchors `__pid_base`, `__gp`, and `___dso_handle`. It consumes linker symbols such as `__stack`, `__vectors`, `__datastart`, `__romdatastart`, `__bssstart`, and init/fini array bounds.

## Control Flow
Startup clears PSW, initializes FPSW, stack, and interrupt table, copies `.data`, zeros `.bss`, sets the small-data registers, calls `__rx_init`, optionally starts profiling, calls `_main(0,0,0)`, optionally cleans profiling, and calls `_exit`. Helper loops run preinit/init arrays forward and fini arrays backward while skipping null and `-1` entries.

## Dependencies
It depends on linker-script symbols, RX control-register instructions, optional `__RX_DISALLOW_STRING_INSNS__` handling, optional `_RX_PID` small-data mode, and optional `PROFILE_SUPPORT` from `gcrt0.S`.

## Integration Points
This is the first user-mode code for RX bare-metal programs. `crtn.S` completes the `.init` and `.fini` sections that this file opens, and `exit.S` calls `__rx_fini` on termination.

## Risks
Incorrect linker symbols corrupt startup memory operations. The default `argc`, `argv`, and `envv` are zero unless another startup path supplies arguments. Init-array ordering and RX small-data register assumptions must match GCC and the linker script.

## Test/Build Signals
Build signals include successful assembly for plain and profiled variants and link resolution of all startup symbols. Runtime smoke tests should verify data copying, BSS clearing, constructors/destructors, and termination under the RX monitor.
