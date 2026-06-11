# Research: sources/lttng-tools/src/common/kernel-probe.cpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/kernel-probe.cpp`
- Purpose: implements the runtime representation for `lttng_kernel_probe_location` variants, currently address-based and `symbol+offset`, including creation, destruction, copy, equality, hashing, payload serialization/deserialization, and MI/XML serialization.
- Important symbols: `lttng_kernel_probe_location_*_create`, getters like `*_address_get_address` / `*_symbol_get_name`, dispatchers `lttng_kernel_probe_location_serialize`, `*_create_from_payload`, `*_copy`, `*_hash`, and per-type function pointers stored in the base object (`equal`, `serialize`, `hash`, `mi_serialize`).
- Dependencies/integration: depends on internal comm structs from `lttng/kernel-probe-internal.hpp`, dynamic payload/buffer APIs, hashtable hash helpers, `mi_writer`, and `container_of`; this is the bridge between in-memory kernel probe rules and on-the-wire / MI representations used by sessiond/CLI paths.
- Risks/study notes: many invalid-type paths `abort()` instead of recovering; `serialize` appends raw comm structs, so ABI/layout in the internal headers matters; deserialization carefully validates NUL-terminated symbol strings and sizes, which is the key safety boundary to study.
