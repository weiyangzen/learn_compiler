# Research: sources/lttng-tools/src/bin/lttng-sessiond/lttng-channel-from-config.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/lttng-channel-from-config.cpp`
- Purpose: converts modern `recording_channel_configuration` objects into legacy heap-owned `lttng_channel` instances.
- Important symbols: `make_lttng_channel()` allocates with `lttng_channel_create_internal()`, copies base attributes, then populates extended attributes such as blocking timeout, allocation/preallocation policies, watchdog interval, and automatic memory reclamation age.
- Dependencies/configuration: relies on `lttng_channel_*` internal ABI, `make_unique_wrapper`, `LTTNG_OPTIONAL_SET`, and config enums from `recording-channel-configuration.hpp`.
- Integration role: adapter layer for older downstream code paths that still read `lttng_channel*` instead of configuration objects.
- Risks/study notes: uses `reinterpret_cast` into `attr.extended.ptr`, so correctness depends on the legacy `lttng_channel` layout contract; throws on allocation failure or overlong channel names.
