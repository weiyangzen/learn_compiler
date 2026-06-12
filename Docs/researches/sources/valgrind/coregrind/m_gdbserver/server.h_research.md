# Research: sources/valgrind/coregrind/m_gdbserver/server.h

## Purpose
`server.h` is the central internal header for Valgrind's embedded GDB remote server. It binds the remote protocol layer, inferior/thread bookkeeping, signal translation, utility routines, register cache, and Valgrind-specific lifecycle APIs into one include surface used by the gdbserver implementation.

## Important APIs/data structures
- Lifecycle and connection APIs: `gdbserver_init`, `server_main`, `gdbserver_terminate`, `remote_desc_activity`, `remote_connected`, `remote_finish`, and `remote_utils_output_status`.
- Output APIs: `monitor_output`, `reset_valgrind_sink`, and `print_to_initial_valgrind_sink`.
- Signal APIs: `gdbserver_signal_encountered`, `gdbserver_deliver_signal`, `gdbserver_pending_signal_to_report`, `gdbserver_process_exit_encountered`, and `pass_signals`.
- Thread/inferior structures: `struct inferior_list`, `struct inferior_list_entry`, opaque `struct thread_info`, and exported thread list functions such as `add_thread`, `remove_thread`, `gdb_id_to_thread`, and `inferior_target_data`.
- Remote packet helpers: `putpkt`, `getpkt`, `decode_m_packet`, `decode_M_packet`, `decode_X_packet`, `prepare_resume_reply`, `heximage`, and `C2v`.
- Buffer constants: `PBUFSIZ`, `POVERHSIZ`, `DATASIZ`, and `MAXBUFBYTES`.

## Control flow
The header does not implement execution flow, but it defines the shared call graph. Valgrind initializes the embedded server, the remote utilities open and poll the GDB/vgdb connection, protocol handlers operate on current inferior/thread state, and target operations from `target.h` handle execution, memory, and register access. Error recovery is routed through `error` and `VG_MINIMAL_LONGJMP(toplevel)`, while fatal errors call `VG_(exit)`.

## Dependencies
The file depends heavily on Valgrind core public headers for basic types, memory allocation, libc replacements, syscall wrappers, thread state, client requests, options, and gdbserver hooks. It also includes `regcache.h`, `gdb/signals.h`, `target.h`, and `remote-utils-shared.h`.

## Integration points
`server.h` is the public glue between `server.c`, `remote-utils.c`, `inferiors.c`, `signals.c`, `utils.c`, the register cache, and `target.c`. Its libc macro remapping ensures imported GDB-server code uses Valgrind's allocation and string helpers rather than host libc calls.

## Risks
The header exposes many globals and cross-module entry points, so signature drift breaks several compilation units at once. The libc macro replacement layer can also surprise code that expects standard semantics. Packet buffer sizing must stay synchronized with `vgdb.c`, and the comments explicitly warn about that coupling.

## Test/build signals
Compile-time coverage should include every platform that builds `m_gdbserver`, because this header selects Valgrind and OS-specific definitions. Runtime signals include successful vgdb/GDB connection setup, packet exchange, signal stop reporting, and large register/memory packet handling within `PBUFSIZ`.
