# Research: sources/valgrind/coregrind/m_gdbserver/target.c

## Purpose
`target.c` implements the architecture-independent target side of Valgrind's GDB server. It synchronizes Valgrind threads with gdbserver inferiors, manages stop/resume state, dispatches register operations to the selected low-level architecture adapter, validates memory access, manages watchpoint/syscall/exit stop reporting, and resolves TLS addresses.

## Important APIs/data structures
- `static struct valgrind_target_ops the_low_target` holds the selected architecture adapter.
- Stop/resume state includes `stop_pc`, `resume_pc`, `stepping`, `stopped_data_address`, `vki_signal_to_report`, `vki_signal_to_deliver`, `sysno_to_report`, and process-exit report fields.
- Public target APIs include `valgrind_initialize_target`, `valgrind_resume`, `valgrind_wait`, `valgrind_fetch_register`, `valgrind_store_register`, `valgrind_read_memory`, `valgrind_write_memory`, watchpoint helpers, syscall helpers, and TLS lookup.
- Shadow register support is built with `initialize_shadow_low`, `build_shadow_arch`, and `get_arch`.
- Data-copy helpers `VG_(dmemcpy)` and `VG_(transfer)` centralize change detection for register transfers.

## Control flow
Initialization selects one `*_init_architecture` function using `VGA_*` compile-time architecture macros. On each stop, `valgrind_wait` updates thread records, handles pending exit state, chooses a stop signal, selects the current inferior from the interrupted or running Valgrind thread, and records `stop_pc`. On resume, `valgrind_resume` clears stale watchpoint/syscall state, records GDB's signal-delivery choice, sets stepping mode, and detects PC changes made by GDB. Register fetch/store calls validate register numbers, find the current thread's `ThreadState`, then delegate to `the_low_target.transfer_register`.

## Dependencies
The file depends on `server.h`, `target.h`, `regdef.h`, `regcache.h`, `valgrind_low.h`, `gdb/signals.h`, and Valgrind core modules for address-space validation, thread state, translation invalidation context, debuginfo, and tool memory tracking.

## Integration points
Protocol handlers call these APIs for GDB packets such as register read/write, memory read/write, continue/step, watchpoint insertion, and TLS queries. Architecture adapters provide register layout, PC access, XML descriptions, and optional DTV lookup. Tool integration appears in `VG_TRACK` stack growth notifications and `track_post_mem_write` notifications after debugger memory writes.

## Risks
Thread synchronization ignores `VgTs_Init` threads to avoid duplicate GDB threads, so early-process behavior is delicate. `current_inferior` must be valid before register or memory operations. `hostvisibility` deliberately widens memory access from client memory to Valgrind internal memory and is security/debug-policy sensitive. TLS lookup depends on a generated `getoff-<platform>` helper and hardcoded static-TLS formulas, with missing platform support explicitly returning false.

## Test/build signals
Build coverage must include every architecture branch in `valgrind_initialize_target`. Runtime signals include GDB attach, thread list updates, continue/step behavior, breakpoint and watchpoint stops, syscall catchpoints, register writes including stack-pointer expansion, memory reads/writes under Memcheck, and TLS variable lookup through GDB.
