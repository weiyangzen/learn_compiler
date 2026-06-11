# Research: sources/perfetto/include/perfetto/tracing.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing.h`
Umbrella include for the C++ public tracing API. It simply aggregates core/time/config/data-source/platform/track-event headers to simplify embedder includes. Dependencies are all the listed tracing headers, so build-time cost is intentionally traded for ergonomics. Risk/study note: comments explicitly call out large-codebase users may prefer stricter IWYU instead.
