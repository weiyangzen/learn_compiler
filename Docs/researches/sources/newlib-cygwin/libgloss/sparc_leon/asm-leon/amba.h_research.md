# Research: sources/newlib-cygwin/libgloss/sparc_leon/asm-leon/amba.h

## Purpose
This header defines LEON3 AMBA Plug & Play constants, decode macros, device-name helpers, register maps, and scan/allocation data structures.

## Important APIs/Data Structures
It exports LEON3 config-space constants, vendor/device IDs, string helpers `vendor_id2str` and `device_id2str`, AMBA decode macros, UART/timer bit definitions, register maps for IRQ controller, APBUART, GPTIMER, and I/O port, `amba_device_table`, `amba_apbslv_device_table`, `amba_confarea_type`, `amba_apb_device`, and `amba_ahb_device`.

## Control Flow
There is no runtime flow outside inline string-helper switch statements. Macros extract vendor, device, IRQ, MBAR, IO base, and memory type fields from AMBA config words.

## Dependencies
It is included through `<asm-leon/leon.h>` by AMBA source files and depends on being excluded from C-only declarations when `__ASSEMBLER__` is defined.

## Integration Points
`amba.c`, `amba_dbg.c`, `amba_driver.c`, and `amba_scan.c` use this as their shared hardware contract. Other LEON drivers use the register maps and allocation APIs declared here.

## Risks
Decode macros perform raw pointer and bit operations without validation. Table sizes are fixed, so hardware with more devices than expected may be truncated by users. The header uses `extern inline`, which can be compiler-mode sensitive.

## Test/Build Signals
Build signals are successful inclusion from C and assembly contexts. Runtime validation should compare decoded AMBA devices and register maps against a known LEON3 system.
