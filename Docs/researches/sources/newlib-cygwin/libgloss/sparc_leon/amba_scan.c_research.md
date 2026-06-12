# Research: sources/newlib-cygwin/libgloss/sparc_leon/amba_scan.c

## Purpose
This file provides lightweight LEON3 AMBA scan helpers that search config space directly without using the global `amba_conf` tables.

## Important APIs/Data Structures
It exports `leon3_ahbslv_scan`, `leon3_getbase`, `leon3_apbslv_scan`, and `leon3_getapbbase`.

## Control Flow
`leon3_ahbslv_scan` linearly scans AHB slave config entries for a vendor/device match. `leon3_getbase` decodes an APB base address from an MBAR and I/O base. `leon3_apbslv_scan` scans APB slaves and fills caller-provided device records. `leon3_getapbbase` finds the GAISLER APB master, derives its APB config base, then scans for requested devices.

## Dependencies
It includes `<asm-leon/leon.h>` and standard C headers, and depends on LEON3 config-space constants and AMBA decode macros.

## Integration Points
This is useful for early or simple drivers that need a direct lookup before the fuller AMBA initialization layer is used.

## Risks
`leon3_getapbbase` assumes an APB master was found; if not, it dereferences address zero plus offset. There is little validation of malformed config entries.

## Test/Build Signals
Build signals are compilation with LEON headers. Runtime checks should query a known APB device and validate decoded base and IRQ values against hardware documentation.
