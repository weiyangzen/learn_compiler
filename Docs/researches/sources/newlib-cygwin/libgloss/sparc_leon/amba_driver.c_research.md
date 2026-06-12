# Research: sources/newlib-cygwin/libgloss/sparc_leon/amba_driver.c

## Purpose
This file allocates discovered LEON AMBA devices to drivers by vendor and device ID.

## Important APIs/Data Structures
It uses external `amba_conf` and exports `amba_get_free_apbslv_devices` plus `amba_get_free_ahbslv_devices`. Output structures are `amba_apb_device` and `amba_ahb_device` from the LEON AMBA header.

## Control Flow
Each function scans the relevant device table, matches vendor/device fields, skips entries already marked in `allocbits`, marks selected entries allocated, decodes IRQ and base addresses, stores them into the caller-provided array, and stops after `nr` devices.

## Dependencies
It includes `<asm-leon/leon.h>` and standard C headers, and depends on `amba_init` having populated `amba_conf` before allocation.

## Integration Points
LEON peripheral drivers call these helpers to claim UARTs, timers, Ethernet, and other AMBA devices without duplicating scan logic.

## Risks
Allocation state is global and not synchronized, so repeated or concurrent probing can affect later drivers. The bit expression uses `(i & (32 - 1))`, which is intended as modulo 32 and should be preserved carefully.

## Test/Build Signals
Build signals are compilation with AMBA type definitions. Runtime tests should call after `amba_init`, request known devices, and verify duplicate calls do not reallocate the same entry.
