# Research: sources/systemtap/runtime/dyninst/runtime.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/runtime.h`
Primary dyninst runtime umbrella header: pulls in platform shims, alloc/copy/io/shm/transport/stat/unwind/session pieces, shared pthread init helpers, ctor/dtor/session lifecycle, and exported bridge functions. It is the integration center for dyninst ABI/runtime behavior. Risks are high because initialization ordering, shared-memory finalization, constructor error deferral, and multi-process semantics are all encoded here.
