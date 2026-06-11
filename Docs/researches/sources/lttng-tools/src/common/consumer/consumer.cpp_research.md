# Research: sources/lttng-tools/src/common/consumer/consumer.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/consumer.cpp`
- Core implementation of the consumer daemon’s runtime: owns global channel/stream/relayd state, sessiond command handling, poll threads, trace-chunk lifecycle, relayd I/O, rotation, cleanup, and snapshot/clear operations.
- Important globals/symbols:
  - `the_consumer_data`, `metadata_ht`, `data_ht`, `consumer_quit`, `data_consumption_paused`.
  - Thread-facing helpers like `notify_thread_lttng_pipe()`, `notify_channel_pipe()`, `read_channel_pipe()`, `update_poll_events()`.
  - Lifecycle functions: `consumer_allocate_channel()`, `consumer_add_channel()`, `consumer_del_channel()`, `consumer_add_data_stream()`, `consumer_add_metadata_stream()`, `consumer_del_metadata_stream()`, `consumer_destroy_relayd()`.
  - I/O paths: `lttng_consumer_on_read_subbuffer_mmap()`, `lttng_consumer_on_read_subbuffer_splice()`, `lttng_consumer_read_subbuffer()`.
  - Thread entrypoints: `consumer_thread_metadata_poll()`, `consumer_thread_data_poll()`, `consumer_thread_channel_poll()`, `consumer_thread_sessiond_poll()`.
  - Rotation/chunking: `lttng_consumer_rotate_*`, `lttng_consumer_create_trace_chunk()`, `lttng_consumer_close_trace_chunk()`.
- Dependencies are broad and define the integration surface: URCU hash tables/iteration, relayd protocol helpers, kernel/UST consumer backends, trace chunk registry, scheduler/timer tasks, sessiond command sockets, index output, and low-level file/socket/pipe operations.
- Integration role:
  - Bridges sessiond control-plane commands into consumer-side objects and worker threads.
  - Dispatches backend-specific work through `the_consumer_data.type` to kernel or UST implementations.
  - Maintains two main consumption loops: metadata poll thread and data poll thread; a third channel poll thread tracks UST channel closure semantics.
  - Coordinates local-file output vs relayd network output, including network sequence numbering and stream registration.
  - Drives rotation and chunk transitions across both local and relayd-backed traces.
- Risks:
  - Very high concurrency complexity: explicit lock ordering, RCU lifetime rules, atomics, and pipe wakeups must stay aligned.
  - “Key stealing” (`steal_stream_key`, `steal_channel_key`) avoids hash collisions but leaves logically dead objects still iterable; easy source of confusion during maintenance.
  - Mixed ownership models: some streams are globally published, others only live on per-channel lists; destruction paths differ.
  - Error handling often converts transport failures into relayd teardown, which is correct operationally but broad in effect.
  - Rotation logic is subtle, especially metadata coherency, empty-packet opening, and sequence-number assumptions for older tracers.
- Study notes:
  - Read this file as four subsystems: object lifecycle, worker threads, output/relayd path, rotation/trace chunks.
  - The `read_subbuffer_ops` callback protocol is central; most backend specialization funnels through it.
  - Locking comments in the header are required context before modifying deletion, timer, or polling code.
