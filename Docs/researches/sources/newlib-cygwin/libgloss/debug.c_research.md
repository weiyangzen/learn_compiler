# Research: sources/newlib-cygwin/libgloss/debug.c

## Purpose
Implements or declares a generic GDB remote debugging stub interface, including packet encoding, memory/register operations, trap setup, and command dispatch hooks. The file is 848 lines and belongs to the `common` libgloss area.

## Important APIs/data structures
- Exported or file-local C entry points: `debuglog`, `hex2digit`, `digit2hex`, `mem2hex`, `hex2mem`, `hex2int`, `getpacket`, `putpacket`, `gdb_event_loop`, `computeSignal`, `set_debug_traps`, `make_return_packet`, `gdb_read_registers`, `gdb_write_registers`, `gdb_read_memory`, `gdb_write_memory`, `gdb_continue`, `gdb_step`, `gdb_kill`, `gdb_last_signal`, `gdb_baudrate`, `gdb_dump_state`, `gdb_detach`, `gdb_set_thread`, `gdb_read_reg`, `gdb_write_reg`, `gdb_exited`, `gdb_terminated`, `gdb_hex`, `gdb_thread_alive`, `gdb_extended`, `gdb_debug`, `gdb_toggle`, `gdb_reset`, `gdb_search`, `gdb_get_query`, `gdb_set`.
- Included interfaces: `"debug.h"`, `<signal.h>`.
- Important data structures: `struct trap_info`.

## Control flow
- Control flow is intentionally shallow: this component defines constants, declarations, or one-step wrappers consumed by adjacent startup/syscall objects.

## Dependencies
- Direct includes are `"debug.h"`, `<signal.h>`.

## Integration points
- Integrated by targets that embed the generic GDB remote stub and provide board-specific getDebugChar/putDebugChar, exception, and register access hooks.

## Risks
- Simulator trap numbers and argument registers are external ABI contracts; mismatches show up only under the matching simulator/debugger.
- The remote debugging stub manipulates packets, memory, and registers directly; malformed packets or target-specific hooks can produce hard-to-diagnose debugger failures.

## Test/build signals
- Debugger validation requires a target stub session that exchanges remote packets, reads/writes memory/registers, and handles continue/step commands.

## File-Specific Notes
- Notable implementation tokens are `trap`.
- Source comments identify the component as: extern struct trap_info hard_trap_info[]; this is a memory fault exception handler, used by mem2hex & hex2mem
