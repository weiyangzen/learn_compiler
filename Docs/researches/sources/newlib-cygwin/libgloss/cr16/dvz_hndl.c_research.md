# Research: sources/newlib-cygwin/libgloss/cr16/dvz_hndl.c

## Purpose

`dvz_hndl.c` implements the CR16 default divide-by-zero trap handler. It forwards the trap to the host service layer for debugger or simulator handling.

## Important APIs and Data Structures

- Exports `void dvz_handler(void)` with `__attribute__((interrupt()))`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_DVZ)`.

## Control Flow

When the dispatch table routes a divide-by-zero trap to `dvz_handler`, the interrupt-qualified function enters the host service layer with the divide-by-zero service code.

## Dependencies

The CR16 compiler must support the `interrupt` function attribute. The syscall header setup must provide `HOST_SERVICE` and `SVC_DVZ`, and the simulator/debugger must understand that service code.

## Integration Points

`intable.c` places `dvz_handler` in the dispatch table. `Makefile.inc` archives this file into `libh.a`, the CR16 handler support library.

## Risks

The handler has no local recovery or reporting path if the host service is unavailable. Its correctness depends on interrupt prologue/epilogue generation from the compiler attribute and the dispatch table index matching the processor trap layout.

## Test and Build Signals

Signals include successful compilation with the interrupt attribute, link maps showing `dvz_handler` in `libh.a`, and simulator tests routing divide-by-zero exceptions to the expected host trap handling.
