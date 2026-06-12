# Research: sources/newlib-cygwin/libgloss/sparc_leon/amba_dbg.c

## Purpose
This file provides optional debug printing of the LEON AMBA Plug & Play configuration table.

## Important APIs/Data Structures
It uses external `amba_conf`, internal `vendor_dev_string`, and public `amba_prinf_config` to format AHB master, AHB slave, and APB slave information. Debug output is controlled by `DEBUG_CONFIG` and `printk`.

## Control Flow
When debug is enabled, vendor/device IDs are converted to strings and each discovered device's config word, IRQ, and memory bars are printed. With debug disabled, formatting buffers are left empty and `printk` compiles away.

## Dependencies
It includes `<asm-leon/leon.h>`, `<stdio.h>`, `<stdlib.h>`, and `<string.h>`, and depends on AMBA decode macros and optional `DEBUG_puts` through `printk`.

## Integration Points
This is a diagnostic companion to `amba.c`; it helps verify bus discovery during board bring-up without changing the core scan logic.

## Risks
The public function name is spelled `amba_prinf_config`, so callers must match that typo. With `DEBUG_CONFIG` disabled the function still walks tables but emits nothing.

## Test/Build Signals
Build signals are successful compile with and without `DEBUG_CONFIG`. Runtime validation is visible, correctly decoded AMBA output on a board with known devices.
