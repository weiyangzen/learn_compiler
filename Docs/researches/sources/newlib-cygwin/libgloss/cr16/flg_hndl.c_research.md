# Research: sources/newlib-cygwin/libgloss/cr16/flg_hndl.c

## Purpose

`flg_hndl.c` implements the CR16 default FLG trap handler. It delegates flag-related trap handling to the simulator or debugger host service.

## Important APIs and Data Structures

- Exports `void flg_handler(void)` with `__attribute__((interrupt()))`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_FLG)`.

## Control Flow

When the processor dispatches the FLG trap to this handler, the interrupt wrapper enters the host service layer with `SVC_FLG`.

## Dependencies

The implementation depends on CR16 interrupt attribute support and definitions for `HOST_SERVICE` and `SVC_FLG`. Runtime behavior depends on simulator/debugger handling of the FLG service code.

## Integration Points

`intable.c` references `flg_handler` in the default dispatch table. `Makefile.inc` includes the source in `libh.a`.

## Risks

There is no local fallback if the service returns or is unsupported. A wrong dispatch table slot or mismatched service code would misreport trap cause to the host environment.

## Test and Build Signals

Signals include successful handler compilation, `flg_handler` resolving when `intable.c` is linked, and trap tests reaching the debugger/simulator FLG handling path.
