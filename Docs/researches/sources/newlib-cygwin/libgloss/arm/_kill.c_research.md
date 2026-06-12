# Research: sources/newlib-cygwin/libgloss/arm/_kill.c

## Purpose

`arm/_kill.c` implements ARM `_kill` and the shared semihosting termination helper.

## Important APIs and Data Structures

Important APIs are `_kill(int pid,int sig)` and noreturn `_kill_shared(int pid,int sig,int reason)`. It uses `SIGABRT`, ADP stopped reason constants, `do_AngelSWI`, `AngelSWI_Reason_ReportException`, `AngelSWI_Reason_ReportExceptionExtended`, and fallback `SWI_Exit`.

## Control Flow

`_kill` maps `SIGABRT` to runtime-error termination and other signals to application-exit termination. `_kill_shared` builds a two-int block under `ARM_RDI_MONITOR`, chooses the extended or legacy report-exception reason based on feature support, invokes semihosting, or emits legacy `swi SWI_Exit` when no RDI monitor is configured.

## Dependencies

It depends on `_ansi.h`, `<signal.h>`, `swi.h`, and semihosting feature helpers supplied elsewhere in ARM libgloss.

## Integration Points

This helper is shared with `_exit.c` and is part of rdimon/rdpmon monitor termination behavior.

## Risks

The implementation intentionally discards pid. Extended semihosting passes a parameter block, while legacy handling may pass only the reason value; this ABI split is delicate.

## Test and Build Signals

Build signals include successful ARM/Thumb assembly emission for the SWI path and linked feature helpers. Runtime signals include correct debugger stop reasons for abort and normal exit.
