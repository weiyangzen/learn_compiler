# Research: sources/newlib-cygwin/libgloss/mips/vr5xxx.S

## Purpose
This MIPS VR5xxx support file implements CPU-specific runtime helpers for timer polling, cache flushing, and bus-error handling on VR5432/VR5000-class processors.

## Important APIs/Data Structures
Important symbols: `__cpu_timer_poll`, `__cpu_flush`, `__buserr_cnt`, `__buserr`, `__default_buserr_handler`, `__restore_buserr_handler`, `__buserr_count`, `__k1_save`, `__buserr_do`, `__exception_code`, `__exception_code_end`, `__previous`, plus 4 more. Macros/constants: `IMPL_VR5432`, `VR5000_2NDLINE`, `VR5432_LINE`, `VR5432_SIZE`. Weak symbols: none visible in this file.

## Control Flow
`__cpu_timer_poll` reads timer/counter state, `__cpu_flush` identifies processor/cache configuration and flushes instruction/data/secondary caches, and the bus-error helpers install, restore, and count default bus-error handling paths.

## Dependencies
It depends on MIPS CP0 registers, cache op encodings, PRID implementation constants such as `IMPL_VR5432`, cache geometry constants, and exception-vector/linker-visible bus-error symbols.

## Integration Points
Board startup or diagnostics can call these exported helpers before or during monitor execution to synchronize caches and recover from bus errors.

## Risks
Cache geometry is partly hard-coded, so using this on an incompatible MIPS variant can leave stale cache lines or corrupt exception handling.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that MIPS board-support builds should assemble this with the expected MIPS ISA mode and cache-op support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
