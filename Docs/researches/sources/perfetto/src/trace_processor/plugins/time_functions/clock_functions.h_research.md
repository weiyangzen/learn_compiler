# Research: sources/perfetto/src/trace_processor/plugins/time_functions/clock_functions.h

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/time_functions/clock_functions.h`
Purpose: defines four SQLite scalar functions inline: `__intrinsic_abs_time_str`, `__intrinsic_to_monotonic`, `__intrinsic_to_realtime`, and `__intrinsic_to_timecode`. Important symbols are the four function structs and their `Step` bodies. Dependencies include `ClockConverter`, status-or handling, and SQLite helper wrappers. Integration role: query-time timestamp formatting/conversion using the trace’s clock domain mapping. Risks: conversion failures return NULL instead of error, which is user-friendly but can mask bad clocks; `ToTimecode` assumes raw nanoseconds and emits a simple `hh:mm:ss ms us ns` string without day rollover semantics. Study notes: all functions typecheck strictly, only integers accepted, nulls propagate null.
