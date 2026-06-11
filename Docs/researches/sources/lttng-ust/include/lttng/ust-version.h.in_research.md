# Research: sources/lttng-ust/include/lttng/ust-version.h.in

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/ust-version.h.in`
Purpose: template for the generated public version header. It contains placeholders for semantic version components, version string, and soname major values used elsewhere. Integration role is configure-time substitution feeding `ust-tracer.h` and version-reporting APIs; risk is that the header is not useful until generated.
