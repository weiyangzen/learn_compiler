# Research: sources/uclibc-ng/libpthread/nptl_db/td_symbol_list.c

## Purpose

`td_symbol_list.c` maps libthread_db descriptor indexes to symbol names and wraps global symbol lookup in the inferior libpthread.

## Important APIs/Data Structures

Important APIs are `td_symbol_list(void)` and hidden `td_lookup(struct ps_prochandle *, int, psaddr_t *)`. The key data structure is `symbol_list_arr[]`, generated from `structs.def` plus architecture thread-self descriptor names.

## Control Flow

`td_symbol_list` returns the static string table. `td_lookup` asserts a valid index, then calls `ps_pglobal_lookup(ps, LIBPTHREAD_SO, symbol_list_arr[idx], sym_addr)`.

## Dependencies

It depends on `thread_dbP.h`, `structs.def`, `LIBPTHREAD_SO` from the build, and the debugger's `ps_pglobal_lookup` callback.

## Integration Points

All descriptor, variable, and event address discovery goes through this table. It must match the enum generated in `thread_dbP.h` and the symbols emitted by `db_info.c`.

## Risks

A mismatched table index or wrong libpthread soname produces incorrect lookups or `TD_ERR` from higher-level APIs. Assertions only protect debug builds.

## Test/Build Signals

Signals are `td_symbol_list()` returning expected names and successful `td_lookup` for `nptl_version`, thread lists, event symbols, and `_thread_db_*` descriptors.
