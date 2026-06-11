# Research: sources/sysprof/src/libsysprof/sysprof-time-span.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-time-span.h`
- Public value type representing `[begin_nsec, end_nsec]` with several inline helpers for duration, normalization, ordering, clamping, formatting, and equality.
- Important configuration: hides inline helpers from GObject introspection via `#ifndef __GI_SCANNER__`; depends on `sysprof-capture.h` for time constants like `SYSPROF_NSEC_PER_SEC`.
- Risks/study notes: `sysprof_time_span_normalize()` divides by allowed duration without guarding against zero-length `allowed`; formatting uses microseconds/milliseconds/seconds thresholds only.
