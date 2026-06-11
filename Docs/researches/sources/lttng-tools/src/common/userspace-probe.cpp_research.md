# Research: sources/lttng-tools/src/common/userspace-probe.cpp

Source group: `group-007337-129ebbba69c0`
Grouped report: `Docs/researches/groups/group-007337-129ebbba69c0_research.md`

## `sources/lttng-tools/src/common/userspace-probe.cpp`
- Purpose: manage userspace probe locations for functions and SDT tracepoints, including creation, copying, equality/hash, payload serialization/deserialization, flattening, MI export, and binary fd tracking.
- Important symbols: lookup-method factories/destroy/get-type; creation APIs `lttng_userspace_probe_location_function_create*` and `...tracepoint_create*`; equality/hash functions; payload serializers/deserializers for location subtype and lookup method; flatteners for contiguous in-memory forms; MI serializers; getters for binary path/name/fd/instrumentation.
- Dependencies: fd handles, dynamic/payload buffers, hashtable hash helpers, MI writer, alignment helper, string duplication helpers, userspace probe internal structs/enums, POSIX file APIs.
- Integration role: bridges user-facing probe specifications with transportable payloads and runtime-resolved binary references needed by downstream tracing components.
- Risks: multiple checks appear to use `if (!binary_fd)` after `fd_handle_create(binary_fd)`, which tests the integer fd instead of the handle pointer and misbehaves for fd `0`; `lttng_userspace_probe_location_create_from_payload()` asserts `lookup_method` non-null even though the deserializer explicitly uses `nullptr` for the default function lookup method, suggesting a bug in default-method payload handling; flattening stores internal pointers into the output buffer, so consumers must treat the flattened blob as self-contained and immovable.
- Study notes: equality intentionally includes device/inode comparison of opened binaries, not just path strings, which avoids false equality across replaced files; serialization pushes fd handles into payload side channels rather than embedding raw integers in the byte stream.
