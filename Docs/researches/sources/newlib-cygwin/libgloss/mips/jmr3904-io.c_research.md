# Research: sources/newlib-cygwin/libgloss/mips/jmr3904-io.c

## Purpose
Implements board-specific serial I/O and memory-size reporting for the JMR3904 target.

## Important APIs/Data Structures
Exports `inbyte`, `outbyte`, `board_serial_init`, `hardware_init_hook`, and `get_mem_info`. Defines MMIO helpers `READ_UINT8/16` and `WRITE_UINT8/16`, diagnostic serial register addresses under `DIAG_BASE`, baud-rate constants, and local `struct s_mem`.

## Control Flow
`inbyte` polls `DIAG_SLDISR` until receive-ready bit `0x0001` is set, reads `DIAG_RFIFO`, clears the status bit, and returns the byte. `outbyte` polls for transmit-ready bit `0x0002`, writes `DIAG_TFIFO`, and clears status. Startup calls `hardware_init_hook`, which calls `board_serial_init`. `get_mem_info` stores linker-provided `_mem_size`.

## Dependencies
Depends on board MMIO at `0xfffff300`, volatile memory access, and linker symbol `_mem_size`.

## Integration Points
Used by crt0/libgloss console paths that call `inbyte`, `outbyte`, and `get_mem_info`; `hardware_init_hook` is a conventional crt0 hook.

## Risks
Polling loops can hang if hardware is absent or status bits differ. The MMIO addresses are hard-coded and target-specific. `get_mem_info` casts a linker symbol address to an integer size.

## Test/Build Signals
Board or simulator tests should verify serial transmit/receive and linker script definition of `_mem_size`. Builds must link without duplicate `hardware_init_hook` or `get_mem_info`.
