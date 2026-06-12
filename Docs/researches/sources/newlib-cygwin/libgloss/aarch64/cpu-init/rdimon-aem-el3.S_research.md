# Research: sources/newlib-cygwin/libgloss/aarch64/cpu-init/rdimon-aem-el3.S

## Purpose

`rdimon-aem-el3.S` supplies an override `_cpu_init_hook` for AArch64 AEM validation models. It installs exception vectors and configures a flat memory mapping or R-profile MPU background before C runtime startup continues.

## Important APIs and Data Structures

Important entry points and structures are `_cpu_init_hook`, `_init_vectors`, `_flat_map`, the `vectors` table, `ventry` macro, and the level-1 table `ttb`. It also uses `AngelSVC` constants through `svc.h` and calls `write`/`exit` on exceptions.

## Control Flow

`_cpu_init_hook` saves `x30`, calls vector initialization, calls flat mapping setup, restores the link register, and returns. Exception vector entries branch to handlers that write a diagnostic to fd 2 and exit with status 126. Non-R-profile setup programs translation registers, MAIR, TCR, SCTLR, and SVE vector length when available.

## Dependencies

It depends on AArch64 privileged registers, `newlib.h`, `svc.h`, linker placement for the page table, and external C symbols `write` and `exit`.

## Integration Points

This file integrates with `crt0.S` through the weak `_cpu_init_hook` hook. Specs can include the produced object when targeting AEM validation platforms.

## Risks

The code assumes privileged execution and specific exception levels. Wrong profile macros, unavailable EL3 registers, or incorrect page-table assumptions can trap before diagnostics work.

## Test and Build Signals

Build signals are clean preprocessing and assembly for AArch64. Runtime signals are successful startup on AEM, exception vectors reporting failures, and no early translation or SVE register faults.
