# Research: sources/newlib-cygwin/libgloss/sparc/erc32-stub.c

## Purpose
This file adapts the generic SPARC GDB remote debugging support to ERC32/SIS-style targets.

## Important APIs/Data Structures
It defines `NUMREGS 72`, `enum regnames`, `struct trap_entry`, `hard_trap_info`, and functions including `exception_handler`, `set_mem_fault_trap`, `handle_exception`, `breakpoint`, `bad_trap`, `soft_trap`, `flush_i_cache`, `target_reset`, `target_read_registers`, `target_write_registers`, `target_dump_state`, and `write_pc`.

## Control Flow
Trap setup patches TBR entries with first-level trap vectors. Exception handling spills register windows, skips the software breakpoint instruction when needed, maps trap type to a signal, and enters the GDB event loop. Register read/write functions marshal the SPARC register file to GDB packet format and preserve CWP bits.

## Dependencies
It includes `string.h`, `signal.h`, `debug.h`, `asm.h`, and `slite.h`, and depends on external debug framework symbols such as `gdb_event_loop`, `packet_in_buf`, `packet_out_buf`, `mem_err`, and trap assembly from `traps.S`/support files.

## Integration Points
`Makefile.inc` includes this in `liberc32.a`. It provides the ERC32-specific glue below the shared remote-debug protocol support.

## Risks
Direct trap-vector patching is sensitive to TBR state and instruction encoding. `target_write_registers` depends on stack-window layout, and `flush_i_cache` is intentionally empty for SIS-like standard SPARC behavior.

## Test/Build Signals
Build signals are successful compilation with the debug support headers and link resolution of trap/debug globals. Runtime validation is GDB remote attach, register read/write, memory access fault handling, breakpoint, continue, and single-step behavior.
