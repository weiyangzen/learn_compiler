# Research: sources/lttng-modules/include/lttng/events-internal.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/lttng/events-internal.h`
- Central private header for the LTTng kernel tracer. It defines the internal object model for events, enablers, sessions, channels, counters, metadata, bytecode runtimes, notifiers, transports, trackers, and context fields, plus a large set of subsystem APIs.
- Key private wrappers mirror public objects through `priv`/`pub` pairing: `lttng_kernel_event_common_private`, `..._session_common_private`, `..._recorder_private`, `..._notifier_private`, `..._channel_*_private`, and `lttng_kernel_session_private`. This is the main encapsulation pattern visible in the header.
- Syscall tracing internals are represented by `lttng_kernel_syscall_table`, with separate dispatch tables for native/compat and entry/exit paths, plus wildcard/unknown syscall buckets and an active filter. Bytecode internals are represented by `lttng_kernel_bytecode_node` and `..._runtime`, with interpreter hooks and runtime-linked context.
- Context handling is another major subsystem: `lttng_kernel_ctx_field`, `lttng_kernel_ctx`, perf-counter context state, many `lttng_add_*_to_ctx(...)` helpers, and inline type downcasts such as `lttng_kernel_get_type_integer(...)`.
- The header is full of configuration gates. Unsupported features often degrade to inline stubs returning `-ENOSYS`, `-ENOENT`, or no-op behavior for syscalls, kprobes, uprobes, kretprobes, perf counters, and namespace contexts.
- Risks/study notes: this file is the architectural map of the module and also a coupling hotspot. The most useful study path is: enabler -> event creation/matching -> bytecode linking -> channel/session ownership -> metadata/transport emission. Also note the heavy use of Linux list/hlist/container patterns and version/config conditionals.
