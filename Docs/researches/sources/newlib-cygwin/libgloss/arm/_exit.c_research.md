# Research: sources/newlib-cygwin/libgloss/arm/_exit.c

## Purpose

`arm/_exit.c` implements ARM process exit by delegating to the shared kill/semihosting termination path.

## Important APIs and Data Structures

Important APIs are `_exit(int status)` and external noreturn `_kill_shared(int,int,int)`. It uses `ADP_Stopped_ApplicationExit` from `swi.h`.

## Control Flow

`_exit` calls `_kill_shared(-1, status, ADP_Stopped_ApplicationExit)` and never returns. The pid is ignored by monitor implementations; the status becomes the signal/status payload.

## Dependencies

It depends on `_ansi.h`, `swi.h`, and `_kill_shared` from `_kill.c`.

## Integration Points

This file provides the libc termination hook for ARM monitor and semihosting libraries.

## Risks

All actual behavior is in `_kill_shared`; any ABI bug there affects both `_exit` and `_kill`.

## Test and Build Signals

Build signals are resolved `_exit` and `_kill_shared`. Runtime signals are monitor receipt of an application-exit report or legacy SWI exit.
