# Research: sources/lttng-ust/src/common/tracer.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/tracer.h`
- Purpose: common tracer-level constants, client-type IDs, and internal transport/context/channel allocation APIs.
- Important symbols: CTF/TSDL magic/version macros, `enum lttng_client_types`, transport register/find APIs, dummy context helpers, `lttng_context_is_app`, and channel alloc/free helpers.
- Dependencies/configuration: pulls in `common/events.h`; also extends ringbuffer reservation flags with tracer-specific bits.
- Integration role: cross-cutting internal header connecting event/tracer infrastructure to transport implementations and context providers.
- Risks: client type enum is consumer-facing glue, so value stability matters; many functions are internal ABI despite hidden visibility.
- Study notes: useful as the “registry” header for transports and channel/common allocations, not for ringbuffer mechanics directly.
