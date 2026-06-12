# Research: sources/newlib-cygwin/libgloss/sparc_leon/amba.c

## Purpose
This file scans and initializes the LEON3 AMBA Plug & Play bus configuration and exposes selected core device addresses.

## Important APIs/Data Structures
It defines global `amba_conf`, `LEON3_IrqCtrl_Regs`, `LEON3_GpTimer_Regs`, `LEON3_GpTimer_Irq`, `amba_init_done`, and functions `amba_find_apbslv_addr` and `amba_init`.

## Control Flow
`amba_init` is idempotent. It clears `amba_conf`, scans fixed AHB master and slave configuration areas, detects APB master bridges, scans APB slaves behind them, locates IRQMP and GPTIMER devices, records their register pointers/IRQ, and masks interrupts if an IRQ controller is found. `amba_find_apbslv_addr` searches APB slaves by vendor/device and returns the decoded I/O base.

## Dependencies
It includes `<asm-leon/leon.h>` plus C library headers, and depends on AMBA constants/macros and LEON3 memory-mapped config space.

## Integration Points
Console, timer, interrupt, and driver code consume the global AMBA table and core-device pointers initialized here.

## Risks
The scan assumes fixed maximum counts and valid memory-mapped config areas. The insertion macros do minimal bounds checking; unexpected hardware layouts could overrun logical tables or miss devices.

## Test/Build Signals
Build signals are compilation with LEON headers. Runtime validation should print or inspect discovered AHB/APB devices and verify IRQ/timer globals are nonzero on LEON3 systems that provide them.
