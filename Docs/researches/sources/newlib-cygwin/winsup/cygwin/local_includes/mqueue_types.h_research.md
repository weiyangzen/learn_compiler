# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/mqueue_types.h

Purpose: Defines Cygwin's internal POSIX message queue on-disk and in-memory metadata. It gives the queue path prefix, magic values, packed file layout, message header layout, and per-open runtime handle state.

Important APIs/data structures: `MQI_MAGIC`, `MQ_PATH`, and `MQ_LEN` identify valid queues under `/dev/mqueue/`. `mq_fattr` is the fixed-width file form of `mq_attr`. `mq_hdr` stores queue attributes, head/free indexes, receive waiters, notification PID/event, extension space, and the magic marker. `msg_hdr` stores linked-list next index, message length, and priority. `mq_info` is the runtime holder for the mapped header, section handle/size, file mode, mutex, send/receive condition handles, and open magic.

Control flow: This header has no executable flow beyond structure layout. Queue operations are expected to validate `mqh_magic`, lock `mqi_lock`, traverse `mqh_head`/`msg_next`, update `mqh_free`, and signal `mqi_waitsend` or `mqi_waitrecv`.

Dependencies: Uses Windows `HANDLE`/`SIZE_T`, POSIX `pid_t`/`mode_t`, `struct sigevent`, and fixed-width integer types. The `#pragma pack(push, 4)` block is part of the ABI.

Integration points: Message queue open/create/map code consumes `mq_info`; send/receive/notify code uses `mq_hdr` fields and wait handles. Filesystem code relies on `MQ_PATH` to recognize queue names.

Risks: Layout changes can break existing queue files or cross-process mappings. The comment says 32/64-bit interoperability is no longer a concern, but packed fixed-width fields still form a persistent contract. Corrupt indexes or wrong magic must be handled defensively by users of this header.

Test/build signals: Build should catch missing Windows/POSIX type declarations. Runtime tests should cover queue creation, reopen, send/receive ordering, priority handling, notify event persistence, full/empty wait behavior, and rejection of stale or malformed mapped queue files.
