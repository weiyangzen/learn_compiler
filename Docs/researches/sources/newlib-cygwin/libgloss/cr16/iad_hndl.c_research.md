# Research: sources/newlib-cygwin/libgloss/cr16/iad_hndl.c

## Purpose

`iad_hndl.c` implements the CR16 default illegal-address trap handler. It forwards the trap to the host service layer.

## Important APIs and Data Structures

- Exports `void iad_handler(void)` with `__attribute__((interrupt()))`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_IAD)`.

## Control Flow

When an illegal-address trap is dispatched to `iad_handler`, the function enters the host service layer using the illegal-address service code.

## Dependencies

The file depends on the CR16 compiler's interrupt attribute support and on definitions for `HOST_SERVICE` and `SVC_IAD`. It also depends on simulator/debugger support for the illegal-address service.

## Integration Points

`intable.c` installs `iad_handler` in the default dispatch table. `Makefile.inc` places the object in `libh.a` with the other CR16 trap handlers.

## Risks

The handler does not attempt target-side recovery. Incorrect dispatch placement could send unrelated exceptions through the illegal-address path. If the service macro returns, no explicit follow-up behavior is provided.

## Test and Build Signals

Signals include clean compilation as an interrupt handler, successful linkage with `intable.c`, and debugger/simulator notification when an illegal address is triggered.
