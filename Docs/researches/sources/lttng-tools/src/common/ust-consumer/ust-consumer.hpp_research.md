# Research: sources/lttng-tools/src/common/ust-consumer/ust-consumer.hpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/ust-consumer/ust-consumer.hpp`
- Purpose: public UST-consumer interface exposing command handling, metadata operations, stream/channel teardown, snapshot helpers, memory reclamation, and stall-recovery hooks.
- Important symbols/configuration: whole API is gated by `HAVE_LIBLTTNG_UST_CTL`; the enabled branch declares real entry points, while the disabled branch provides `-ENOSYS`/no-op stubs, with `lttng_ustconsumer_reclaim_stream_memory()` aborting if called without UST support.
- Dependencies: pulls in consumer core types, reclaim result types, exception support, `std::set`, and chrono/optional types through included headers.
- Integration role: header contract between generic consumer code and the UST-specific implementation; also defines the feature-disabled ABI surface so callers can compile unconditionally.
- Risks: the stub branch must match the enabled signatures exactly; one visible inconsistency is the disabled `lttng_ustconsumer_recv_metadata()` stub lacking the `wait` parameter present in the real declaration, which is an ABI/API drift risk if compiled in this mode.
- Study notes: use this file to identify the externally consumed surface of `ust-consumer.cpp`; the most important runtime extension points are `recv_cmd`, `request_metadata`, `reclaim_stream_memory`, and `try_reclaim_current_subbuffer`.
