# Research: sources/lttng-tools/tests/regression/tools/filtering/tp.h

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/filtering/tp.h`
- Purpose: declares the `tp` tracepoint provider and the event field schema used by multiple regression tests.
- Important symbols: `TRACEPOINT_EVENT(tp, tptest, ...)` and `TRACEPOINT_EVENT(tp, tptest_blob, ...)`; field coverage includes integers, network-endian integers, arrays, sequences, strings, floats, and fixed/variable-length blobs with/without media type.
- Dependencies: `<lttng/tracepoint.h>` and `<lttng/tracepoint-event.h>`.
- Integration role: ABI/schema source for tests that validate filtering, notification capture descriptors, and blob handling.
- Risks: comments explicitly avoid changing `tptest` to preserve older tests; field names here are hard-coded in validators elsewhere.
- Study note: `TRACEPOINT_INCLUDE "./tp.h"` is part of the multi-read pattern required by generated probe code.
