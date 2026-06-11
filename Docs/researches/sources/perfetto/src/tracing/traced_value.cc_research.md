# Research: sources/perfetto/src/tracing/traced_value.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/traced_value.cc`
Core implementation of `TracedValue`, `TracedDictionary`, and `TracedArray`, which map C++ values into `DebugAnnotation` pbzero messages. Important behaviors include move-only scoped writing, DCHECK-enforced parent/child sequencing, pointer serialization, dict/array nesting, and optional event-context-based interning of proto type names; main risks are misuse of moved scopes and reliance on debug-only checks for structural correctness.
