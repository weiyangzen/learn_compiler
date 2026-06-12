# Research: sources/newlib-cygwin/libgloss/mips/uhi/uhi_get_ram_range.c

## Purpose
Reports the largest available RAM range for UHI-based targets.

## Important APIs/Data Structures
Exports `_get_ram_range(void **ram_base, void **ram_extent)`. References weak linker symbols `__memory_size` and `__memory_base`.

## Control Flow
The function populates output pointers from linker symbols when they are available; otherwise it can fall back to querying UHI RAM range support.

## Dependencies
Includes `<stdint.h>`, `<errno.h>`, `<mips/uhi_syscalls.h>`, and `<mips/hal.h>`. Depends on weak symbol support and optional UHI `__MIPS_UHI_RAMRANGE`.

## Integration Points
Declared in `hal.h` and used by memory initialization and heap setup code.

## Risks
Weak linker symbols may be zero or absent depending on link script. Host-reported RAM must not overlap program image, stack, or reserved device memory.

## Test/Build Signals
Link with explicit `__memory_base` and `__memory_size` overrides and confirm reported base/extent. Test fallback behavior under a UHI simulator.
