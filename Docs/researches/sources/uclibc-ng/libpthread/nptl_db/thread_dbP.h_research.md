# Research: sources/uclibc-ng/libpthread/nptl_db/thread_dbP.h

## Purpose

`thread_dbP.h` is the private implementation header for libthread_db.

## Important APIs/Data Structures

Important data structures are the symbol index enum generated from `structs.def`, `db_desc_t`, `struct td_thragent`, cached descriptor/address fields, `ta_howto` thread-self discovery state, and `__td_agent_list`. Important macros include `LOG`, `DB_GET_SYMBOL`, `DB_GET_FIELD`, `DB_GET_VALUE`, `DB_PUT_FIELD`, `DB_GET_STRUCT`, and `DB_PUT_STRUCT`.

## Control Flow

The header's macros lazily resolve target symbols, cache descriptor metadata in the thread agent, read and write inferior memory through process-service callbacks, and validate agents by walking the global list.

## Dependencies

It depends on `proc_service.h`, `thread_db.h`, NPTL `pthreadP.h` for bit masks, list helpers, allocation/string headers, and descriptor functions implemented in `fetch-value.c`.

## Integration Points

All listed libthread_db implementation files use this header as their shared internal contract for target memory access and agent validation.

## Risks

Macro side effects are significant: expressions can perform symbol lookup, allocation, and target memory reads. Descriptor cache fields must stay synchronized with `structs.def` and `db_info.c`.

## Test/Build Signals

Signals include successful compilation of every `td_*` file, working descriptor lookups, and debug logging when `__td_debug` is enabled.
