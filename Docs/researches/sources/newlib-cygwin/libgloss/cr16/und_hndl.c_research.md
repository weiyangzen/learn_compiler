# Research: sources/newlib-cygwin/libgloss/cr16/und_hndl.c

## Purpose

`und_hndl.c` implements the CR16 default undefined-instruction trap handler. It forwards undefined-instruction traps to the host service layer.

## Important APIs and Data Structures

- Exports `void und_handler(void)` with `__attribute__((interrupt()))`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_UND)`.

## Control Flow

When an undefined-instruction trap reaches this handler, it invokes the host service macro with the undefined-instruction service code.

## Dependencies

The file depends on interrupt attribute support in the CR16 compiler and definitions for `HOST_SERVICE` and `SVC_UND`. Runtime handling depends on the simulator/debugger.

## Integration Points

`intable.c` references `und_handler` in the default dispatch table. `Makefile.inc` builds it into `libh.a`.

## Risks

No local diagnostic or recovery occurs if the host service is missing. Correctness depends on dispatch-table slot accuracy and on the service code matching the simulator's undefined-instruction trap model.

## Test and Build Signals

Signals include clean compilation, successful linkage with `intable.c`, and simulator/debugger trap notification for undefined instruction tests.
