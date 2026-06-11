# Research: sources/lttng-tools/include/lttng/kernel-probe-internal.hpp

Source group: `group-007311-2d94419372d2`
Grouped report: `Docs/researches/groups/group-007311-2d94419372d2_research.md`

## `sources/lttng-tools/include/lttng/kernel-probe-internal.hpp`
Purpose: internal polymorphic model and serialization for kernel probe locations. Important symbols: callback typedefs for equality/serialization/hash/MI; packed comm structs for generic/symbol/address payloads; base `lttng_kernel_probe_location` plus symbol/address subclasses; copy/hash/MI/serialize/deserialization helpers. Dependencies: fd-handle/common macros, public kernel-probe API, error codes, payload types, MI writer. Integration role: shared infrastructure used by kernel kprobe event rules and likely other probe-related paths to represent stable probe locations. Risks/study notes: there is a duplicated `kernel_probe_location_equal_cb` typedef declaration, indicating header duplication noise; as with other polymorphic packed formats, type-tag/layout compatibility is critical.
