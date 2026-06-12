# Research: sources/valgrind/coregrind/m_gdbserver/inferiors.c

## Purpose

`inferiors.c` manages the embedded gdbserver's thread/inferior list. It tracks Valgrind thread IDs, GDB-facing thread IDs, target-private thread data, and per-thread register-cache storage.

## Important APIs/Data Structures

- `struct thread_info` wraps `struct inferior_list_entry` and stores `target_data`, `regcache_data`, and `gdb_id`.
- Global `struct inferior_list all_threads` is the thread list.
- Global `struct thread_info *current_inferior` identifies the currently selected thread for register and memory operations.
- List APIs include `add_inferior_to_list`, `for_each_inferior`, `remove_inferior`, `find_inferior`, and `find_inferior_id`.
- Thread APIs include `add_thread`, `remove_thread`, `clear_inferiors`, `thread_id_to_gdb_id`, `gdb_id_to_thread`, and data accessors.

## Control Flow

`add_thread` allocates and zeroes a `thread_info`, appends it to `all_threads`, initializes `current_inferior` if this is the first thread, stores target data, allocates a register cache, and records the GDB ID. Lookup functions linearly scan the list. Removal detaches the entry and frees its register cache. `clear_inferiors` applies the free callback to every entry and resets head/tail.

## Dependencies

- `server.h` supplies list type declarations, memory/string wrappers, and gdbserver-wide prototypes.
- `regcache.c` supplies `new_register_cache` and `free_register_cache`.
- Callers provide target-specific data, generally a `ThreadState *`.

## Integration Points

`server.c` uses GDB IDs to handle `H`, `T`, `qC`, `qfThreadInfo`, `qsThreadInfo`, and thread extra-info packets. `regcache.c` uses `current_inferior` and per-thread `regcache_data` to fetch/store registers. Target-low code populates and selects entries as Valgrind threads appear.

## Risks

The list is unsynchronized and assumes gdbserver execution is serialized by Valgrind's scheduler/stop model. Linear scans are acceptable for small thread counts but can become costly with many threads. `change_inferior_id` hard-fails after multiple threads exist. `remove_inferior` silently returns if the entry is not found, so stale `current_inferior` references must be avoided by callers.

## Test/Build Signals

Runtime signals include correct GDB thread enumeration, stable thread ID mapping across queries and resumes, no leaks when threads are removed, and valid per-thread register storage after adding/removing threads. Build coverage should include all target-low implementations that call these APIs.
