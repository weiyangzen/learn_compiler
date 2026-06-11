# Research: sources/lttng-tools/tests/regression/tools/filtering/gen-ust-events.c

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/filtering/gen-ust-events.c`
- Purpose: emits repeatable UST tracepoints with scalar, array, string, sequence, float, and blob payloads for filtering/capture tests.
- Important symbols: `tracepoint(tp, tptest, ...)`, `tracepoint(tp, tptest_blob, ...)`, `nr_iter`, `nr_usec`, and the prebuilt payload arrays.
- Dependencies: `tp.h` tracepoint provider definitions, libc networking helpers for `htonl()`, and LTTng-UST tracepoint machinery.
- Integration role: canonical event generator consumed by filtering, notification-capture, and trace-validation tests.
- Risks: comment says “Generate 30 events” but default is `100`; command-line parsing is minimal (`atoi` only); payload shapes must stay aligned with validators elsewhere.
- Study note: the wire-visible schema is defined in `tp.h`, while this file fixes the runtime values.
