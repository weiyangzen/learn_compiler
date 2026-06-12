# Research: sources/valgrind/include/pub_tool_signals.h

## Purpose

`pub_tool_signals.h` exposes limited tool-facing signal helpers: an internal fault catcher hook and SIGCHLD ignore bookkeeping.

## Important APIs and Data Structures

`fault_catcher_t` is a callback taking a signal number and fault address. `VG_(set_fault_catcher)` installs a catcher for dangerous internal memory probing and returns the previous catcher. `ht_sigchld_ignore` is a `VgHashTable*` of PIDs whose SIGCHLD should be ignored. `ht_ignore_node` is a hash-table node with `next` and `key` fields, where the key represents a PID.

## Control Flow

A tool that probes unsafe memory can install a fault catcher, perform the dangerous operation, and restore the previous catcher. The catcher is not expected to return. SIGCHLD ignore state is maintained through the exported hash table.

## Dependencies

It includes `pub_tool_basics.h` for `Addr`, `Int`, and word types, and `pub_tool_hashtable.h` for `VgHashTable`.

## Integration Points

Memcheck leak checking is the documented consumer of `VG_(set_fault_catcher)`. SIGCHLD ignore tracking integrates with process and signal handling around child processes.

## Risks

The header itself notes the fault catcher is a narrow facility and should ideally not be broadly needed. Returning from a fault catcher violates the documented expectation. Global hash-table state requires disciplined node allocation and removal.

## Test and Build Signals

Signals include controlled fault-probing tests, catcher restore tests, SIGCHLD ignore table insertion/removal behavior, and hash-table node layout compatibility.
