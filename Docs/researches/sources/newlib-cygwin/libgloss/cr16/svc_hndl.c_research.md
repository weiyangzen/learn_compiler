# Research: sources/newlib-cygwin/libgloss/cr16/svc_hndl.c

## Purpose

`svc_hndl.c` implements the CR16 default supervisor-call trap handler. It forwards SVC traps to the host service layer.

## Important APIs and Data Structures

- Exports `void svc_handler(void)` with `__attribute__((interrupt()))`.
- Includes `<sys/syscall.h>`.
- Uses `HOST_SERVICE(SVC_SVC)`.

## Control Flow

When an SVC trap is dispatched to `svc_handler`, the interrupt-qualified function invokes the host service with the SVC trap code.

## Dependencies

The implementation depends on CR16 compiler support for interrupt handlers and on `HOST_SERVICE` plus `SVC_SVC` definitions. It requires simulator/debugger support to interpret the SVC trap.

## Integration Points

`intable.c` places `svc_handler` in the dispatch table. `Makefile.inc` archives it into `libh.a`, which provides default handler coverage for linked programs.

## Risks

The handler is only a forwarding shim; unsupported host handling leaves no local behavior. It must be installed in the correct dispatch slot for supervisor calls. Interrupt ABI mismatches can corrupt trap return state.

## Test and Build Signals

Signals include successful compilation, dispatch table linkage, and an SVC-triggering test reaching the expected host service/debugger path.
