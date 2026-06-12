# Research: sources/newlib-cygwin/libgloss/aarch64/crt0.S

## Purpose

`crt0.S` is the AArch64 C runtime entry point for bare-metal libgloss. It sets up stack and heap metadata, clears BSS, initializes semihosting handles, runs constructors, parses command-line arguments when available, and calls `main`.

## Important APIs and Data Structures

Key exported symbols are `_mainCRTStartup` and `_start`. Important macros include `FUNCTION`, `GEN_DWORD`, `PTR_REG`, `PTR_SIZE`, and `PTR_LOG_SIZE`. It references `__stack`, `__heap_limit`, `__bss_start__`, `__bss_end__`, `_cpu_init_hook`, `memset`, `initialise_monitor_handles`, `atexit`, `_init`, `_fini`, `main`, and `exit`.

## Control Flow

The entry code obtains heap and stack data from semihosting when `ARM_RDI_MONITOR` is enabled, falls back to linker symbols, aligns the stack, creates a dummy frame, calls `_cpu_init_hook`, clears BSS, initializes monitor file descriptors, registers finalizers, runs `_init`, parses `AngelSVC_Reason_GetCmdLine` output into `argc/argv`, calls `main`, and branches to `exit`.

## Dependencies

It depends on `newlib.h`, `svc.h`, linker-defined memory symbols, the semihosting monitor, and C runtime functions from libc/libgloss.

## Integration Points

This startup object is installed by `aarch64/Makefile.inc` as plain `crt0.o` and RDI-enabled `rdimon-crt0.o`. It is the bridge between linker scripts/specs and the newlib process model.

## Risks

Risks include stack or heap metadata outside ILP32 address range, command-line buffer truncation at 255 bytes, incorrect argv parsing for unusual quoting, and early failures before semihosting handles are initialized.

## Test and Build Signals

Build signals include successful assembly for LP64 and ILP32, little and big endian. Runtime signals include zeroed BSS, valid stdio under rdimon, constructors/destructors running, and `main` receiving expected arguments.
