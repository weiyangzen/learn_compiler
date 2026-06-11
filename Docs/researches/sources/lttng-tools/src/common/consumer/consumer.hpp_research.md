# Research: sources/lttng-tools/src/common/consumer/consumer.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/consumer.hpp`
- Primary public/internal header for the consumer subsystem: defines core structs (`lttng_consumer_channel`, `lttng_consumer_stream`, `consumer_relayd_sock_pair`, local/global context), callback interfaces, and exported operations.
- Important symbols/configuration:
  - Enums for endpoint state, channel output, event loss mode, metadata sync status, subbuffer acquisition status.
  - `lttng_consumer_channel` stores publication state, trace chunk, monitoring/timer state, metadata cache/wait queue, output sizing, lock hierarchy, and UST-specific attributes.
  - `lttng_consumer_stream` stores output FDs, relayd state, metadata state, rotation state, pending reclamation, and the `read_subbuffer_ops` vtable.
  - `lttng_consumer_local_data` contains callback hooks plus command/error/metadata sockets and worker-thread pipes.
  - `lttng_consumer_global_data` owns hash tables and shared process-wide consumer state.
- Dependencies: buffer views, credentials, dynamic arrays, trace chunks, scheduler/task executor, wait queues, sessiond communication structs, optional types, URCU lists, and C/POSIX primitives.
- Integration role:
  - Shared contract between generic consumer logic and backend-specific kernel/UST implementations.
  - Exposes consumer APIs used by command handlers, timer tasks, and stream/channel helpers in adjacent files.
  - Encodes lock nesting requirements directly in field comments; this is effectively part of the subsystem’s safety contract.
- Risks:
  - Structs are large and cross-cutting; changing field semantics can break multiple thread paths.
  - `read_subbuffer_ops` assumes strict lock/ordering guarantees that are only documented here.
  - Duplicate `extern int consumer_quit;` declaration is harmless but suggests header drift.
  - Bitfields and optional state (`pending_metadata_rotation`, metadata coherency flags) make partially-initialized stream states easy to mishandle.
- Study notes:
  - Start with `lttng_consumer_stream` and `read_subbuffer_ops`; that explains how backends plug into the generic polling code.
  - The comments on `streams` vs published hash-table presence are important for teardown reasoning.
  - Treat lock-order comments as normative documentation, not commentary.
