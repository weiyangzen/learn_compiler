# Research: sources/uclibc-ng/libpthread/nptl_db/structs.def

## Purpose

`structs.def` is the central declaration list for pthread structures, fields, symbols, functions, and variables visible to libthread_db.

## Important APIs/Data Structures

The file emits records through macros such as `DB_STRUCT`, `DB_STRUCT_FIELD`, `DB_STRUCT_ARRAY_FIELD`, `DB_SYMBOL`, `DB_FUNCTION`, `DB_VARIABLE`, and `DB_ARRAY_VARIABLE`. Covered items include `pthread`, `list_t`, `td_thr_events_t`, `td_eventbuf_t`, thread lists, NPTL event symbols, `__pthread_keys`, `pthread_key_data`, `link_map.l_tls_modid`, DTV entries, and `pthread.dtvp`.

## Control Flow

There is no standalone runtime flow. Different includers define the macros to generate symbol indexes, exported descriptor constants, cached fields in `td_thragent_t`, and string names for lookup.

## Dependencies

It depends on the includer's macro definitions and on conditional TLS/build macros such as `USE_TLS`, `IS_IN_libpthread`, `TLS_TCB_AT_TP`, and `STRUCTS_DEF_DEFAULTS`.

## Integration Points

It integrates `db_info.c`, `thread_dbP.h`, and `td_symbol_list.c` so producer and consumer agree on descriptor ordering and names.

## Risks

Adding, removing, or reordering entries changes symbol indexes. Conditional entries must stay in lockstep across producer and consumer builds, or libthread_db will look up the wrong descriptor.

## Test/Build Signals

Signals are matching generated `_thread_db_*` symbols, successful `td_symbol_list()` output, and debugger APIs reading all listed fields without `TD_NOCAPAB`.
