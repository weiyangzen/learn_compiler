# Research: sources/lttng-modules/src/lttng-abi.c

Source group: `group-007306-f884b64dcad6`
Grouped report: `Docs/researches/groups/group-007306-f884b64dcad6_research.md`

## `sources/lttng-modules/src/lttng-abi.c`
- Purpose: kernel-facing ABI shim for LTTng control operations. It exposes `/proc/lttng` ioctls, creates anon-inode-backed fds for sessions, channels, metadata streams, event notifiers, counters, and per-stream ring-buffer access.
- Important symbols/config:
  - `lttng_ioctl()` is the top-level control entrypoint for session creation, version queries, tracepoint/syscall lists, quiescence, calibration, and event-notifier group creation.
  - File-op tables partition behavior by object type: `lttng_session_fops`, `lttng_channel_fops`, `lttng_metadata_fops`, `lttng_event_session_fops`, `lttng_event_session_enabler_fops`, `lttng_event_notifier_*_fops`, `lttng_counter_fops`.
  - Kernel-version split: `proc_ops` vs `file_operations` for `/proc/lttng`.
  - Feature gates: `CONFIG_COMPAT`, `CONFIG_HAVE_SYSCALL_TRACEPOINTS`, `CONFIG_LTTNG_EXPERIMENTAL_COUNTER`.
- Dependencies:
  - Heavy coupling to LTTng core/session/event APIs (`lttng_session_create`, `lttng_event_*`, `lttng_kernel_counter_*`, `lttng_metadata_output_channel`).
  - Ring buffer integration through `lib_ring_buffer_*` and transport-specific ops from channel/event-notifier backends.
  - User ABI structs from `lttng/abi.h` and compatibility structs from `lttng/abi-old.h`.
- Integration role:
  - This is the object lifecycle hub: it translates user ABI requests into internal session/channel/event/counter objects and binds them to fd semantics.
  - It also adapts raw ring-buffer ioctls for metadata and data streams, adding LTTng-specific pre/post behavior such as metadata flushing, coherence reporting, and stream statistics getters.
  - Old/new ABI coexistence is handled inline by command translation and struct conversion helpers.
- Risks:
  - Large user-input surface: many `copy_from_user`, length fields, variable-sized trailing payloads, and pointer-chasing paths. Safety depends on strict length checks like `len <= PAGE_SIZE`, enum validation, and padding validation.
  - Lifetime/refcount complexity is high: most create paths pair `anon_inode_getfile`, `lttng_file_ref_get/put`, `fput`, `fd_install`, and session/global locking. Error-path imbalance would leak references or prematurely free owner objects.
  - Some paths intentionally tolerate no failure after object creation; those invariants matter for teardown.
  - Feature support is uneven: several instrumentation types or operations explicitly return `-EINVAL`, `-ENOSYS`, or `WARN_ON_ONCE`.
- Study notes:
  - Read by object family: top-level control fd, session fd, channel fd, metadata stream fd, counter fd, notifier group fd.
  - The event creation trio is split by destination: recorder enablers, counter enablers, and notifier enablers/events.
  - Counter key parsing is notable ABI code: only one dimension is accepted, tokenized string/event-name keys are supported, integer keys are rejected here.
