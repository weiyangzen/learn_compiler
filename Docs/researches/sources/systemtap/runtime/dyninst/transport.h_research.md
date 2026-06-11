# Research: sources/systemtap/runtime/dyninst/transport.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/transport.h`
Declares transport message types, buffer sizes, queue/session/context transport structures, and the transport API. It is ABI/layout critical because these structs live in shared memory and are consumed by transport logic.
