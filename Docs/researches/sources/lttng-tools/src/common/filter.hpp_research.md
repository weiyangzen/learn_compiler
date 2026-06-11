# Research: sources/lttng-tools/src/common/filter.hpp

Source group: `group-007332-8a0c503d1731`
Grouped report: `Docs/researches/groups/group-007332-8a0c503d1731_research.md`

## `sources/lttng-tools/src/common/filter.hpp`
Declares the bytecode symbol iterator API. The surface is small: create, advance, query type/name, destroy. Dependency is `sessiond-comm.hpp` for `lttng_bytecode`. Integration role: this header exposes relocation-table introspection to the rest of the project. Study note: comments document that the iterator starts at the first element immediately after creation, so callers should query before their first `next()` if they want the first symbol.
