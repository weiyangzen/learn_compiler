# Research: sources/valgrind/coregrind/m_gdbserver/target.h

## Purpose
`target.h` declares the high-level Valgrind target interface consumed by the GDB remote protocol implementation. It separates architecture-independent operations such as resume, wait, memory access, register cache access, watchpoints, syscall stops, TLS lookup, and shadow-register management from the low-level architecture implementations.

## Important APIs/data structures
- `struct thread_resume` describes resume mode: `step` and signal `sig`.
- Initialization APIs: `valgrind_initialize_target`, `initialize_shadow_low`, and `valgrind_target_xml`.
- Execution APIs: `valgrind_resume`, `valgrind_wait`, `valgrind_get_ignore_break_once`, single-step setters/getters, and syscall stop helpers.
- Thread/register APIs: `valgrind_thread_alive`, `set_desired_inferior`, `valgrind_fetch_register`, and `valgrind_store_register`.
- Memory and watchpoint APIs: `valgrind_read_memory`, `valgrind_write_memory`, `valgrind_insert_watchpoint`, `valgrind_remove_watchpoint`, and stopped-watchpoint address helpers.
- Utility APIs for low adapters: `get_arch`, `VG_(dmemcpy)`, `VG_(transfer)`, and global `hostvisibility`.

## Control flow
The protocol layer prepares a `thread_resume`, calls `valgrind_resume`, returns control to Valgrind, and later calls `valgrind_wait` to encode the stop reply. While stopped, protocol commands call memory, register, watchpoint, and TLS APIs. Low-level register adapters use `get_arch` and `VG_(transfer)` to map GDB-visible registers into normal or shadow `VexGuestArchState` sets.

## Dependencies
`target.h` depends on `pub_core_basics.h` for `Addr` and `server.h` for `CORE_ADDR`, Valgrind types, and GDB-server context. Its declared low-level helpers assume `ThreadState`, `VexGuestArchState`, and Valgrind transfer directions are available through included server/core headers.

## Integration points
The declarations are implemented mostly in `target.c` and consumed by `server.c` and other protocol code. The low-level files rely on `VG_(transfer)` and `get_arch`, while `valgrind_low.h` defines the architecture-specific operation table that backs these high-level declarations.

## Risks
The interface exposes global debugger policy such as `hostvisibility` and single-step state. Many functions assume execution is stopped and `current_inferior` has been selected, so protocol misuse can read or write the wrong thread. Shadow-register mode changes register numbering by tripling the register set, which must remain synchronized with register cache and XML descriptions.

## Test/build signals
Compilation of all `m_gdbserver` sources validates this header's declarations. Runtime validation should exercise stepping, continuing with a signal, register fetch/store, memory packets, watchpoints, syscall catchpoints, TLS lookups, and toggling shadow-register mode.
