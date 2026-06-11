# Research: sources/lttng-tools/src/bin/lttng-sessiond/ctl-utils.hpp

Source group: `group-007318-449f24e3619d`
Grouped report: `Docs/researches/groups/group-007318-449f24e3619d_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ctl-utils.hpp`
- Purpose: small RAII aliases for LTTng control-plane heap objects.
- Important symbols: `lttng::ctl::session_descriptor` and `lttng::ctl::trigger`, both `unique_ptr` aliases with correct destroy functions.
- Dependencies: `common/make-unique-wrapper.hpp` deleter utility and `lttng/lttng.h`.
- Integration role: removes manual destroy calls when sessiond code consumes ctl-layer descriptors/triggers.
- Risks: only two wrappers are defined here; code using raw ctl pointers elsewhere still needs careful cleanup.
- Study notes: useful when tracing ownership in configuration and trigger-related code.
