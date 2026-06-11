# Research: sources/perfetto/src/trace_processor/core/util/BUILD.gn

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/util/BUILD.gn`
Purpose: GN packaging for low-level utility containers/types used throughout trace processor core. `source_set("util")` exports headers-only utilities like `bit_vector.h`, `flex_vector.h`, `range.h`, `slab.h`, `sort.h`, `span.h`, and `type_set.h`; `perfetto_unittest_source_set("unittests")` builds focused unit tests; optional benchmark target is gated by `enable_perfetto_benchmarks`.

Integration role: foundational target for many other subsystems, including interpreter and tree code. Risks are mainly ABI/build stability because these headers are widely included. Study notes: utilities are mostly header-only, with tests and benchmarks separated cleanly.
