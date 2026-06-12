# Research: sources/newlib-cygwin/libgloss/sparc/salib.c

## Purpose
This file supplies standalone SPARClite board support: register-window trap handlers, trap-vector patching, LED activity, debug serial I/O, and simple read/write routines.

## Important APIs/Data Structures
It defines `enum ledtype`, global `__led_algorithm`, hook `__outbyte_hook`, assembly `win_ovf`, `win_unf`, and `rdtbr`, `struct trap_entry`, `fltr_proto`, `exceptionHandler`, `update_leds`, `inbyte`, `getDebugChar`, `outbyte`, `putDebugChar`, `write`, `read`, and `set_baud_rate`.

## Control Flow
The assembly handlers save/restore SPARC register windows on overflow/underflow. `exceptionHandler` patches trap vectors. LED logic cycles configured patterns. Serial input/output polls status registers through ASI access, with output optionally routed through `__outbyte_hook` while inside debugger handling.

## Dependencies
It includes `sparclite.h` and `asm.h`, and depends on SPARClite ASI register access, board LED address, UART address layout, and `__WINSIZE` supplied by the header.

## Integration Points
`crt0.S` installs `win_ovf` and `win_unf`; debugger stubs use `getDebugChar`, `putDebugChar`, and `exceptionHandler`.

## Risks
Hardware addresses and timing are specific to SPARClite boards. Polling loops can block forever. Register-window handlers must preserve condition-code assumptions, so assembly changes are high risk.

## Test/Build Signals
Build signals are compilation/assembly with SPARClite macros. Runtime validation should cover serial I/O, LED updates, window overflow/underflow traps, and debugger breakpoints.
