# Research: sources/perfetto/include/perfetto/tracing/debug_annotation.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/tracing/debug_annotation.h`
Declares the C++ `DebugAnnotation` base class for custom track-event debug annotations. Important API is virtual `Add(protos::pbzero::DebugAnnotation*)` plus `WriteIntoTracedValue`; the anonymous-namespace `safe_underlying_type` helper suggests adjacent templated serialization code relies on enum-or-not traits. Dependencies are traced-value forward declarations and generated `debug_annotation.pbzero.h`; integration role is custom user-defined argument serialization in tracing. Risk is modest: subclass authors write directly into protozero messages, so they must honor schema expectations.
