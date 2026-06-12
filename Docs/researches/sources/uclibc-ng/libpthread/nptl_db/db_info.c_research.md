# Research: sources/uclibc-ng/libpthread/nptl_db/db_info.c

## Purpose

`db_info.c` is included by libpthread code to emit the magic type, field, variable, symbol, and thread-self descriptors consumed by libthread_db.

## Important APIs/Data Structures

It defines typedef aliases for target structures, `pthread_key_data_level2`, a synthetic large `dtv` array type, descriptor macros `DESC` and `ARRAY_DESC`, `_thread_db_sizeof_*`, `_thread_db_*` field descriptors, and optional `DB_THREAD_SELF` metadata.

## Control Flow

Preprocessor expansion of `structs.def` creates constant size and offset descriptors in libpthread. TLS layout conditionals choose the descriptor for the DTV pointer depending on `TLS_TCB_AT_TP` or `TLS_DTV_AT_TP`.

## Dependencies

Dependencies are `thread_dbP.h`, `tls.h`, `structs.def`, pthread internal structures, and the architecture `DB_THREAD_SELF` macros.

## Integration Points

The file is the producer side of the libthread_db protocol; `fetch-value.c` and `thread_dbP.h` are the consumer side that read these descriptors from the inferior process.

## Risks

Descriptor drift is the core risk. If a field is renamed, reordered, conditionally absent, or byte-swapped incorrectly, debugger APIs will read the wrong target memory.

## Test/Build Signals

Signals include exported `_thread_db_*` symbols in libpthread, successful `td_ta_new` attachment, and debugger tests reading thread lists, events, TLS, and TSD.
