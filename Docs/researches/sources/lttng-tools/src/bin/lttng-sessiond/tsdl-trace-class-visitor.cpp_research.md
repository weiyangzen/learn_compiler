# Research: sources/lttng-tools/src/bin/lttng-sessiond/tsdl-trace-class-visitor.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/tsdl-trace-class-visitor.cpp`
Large TSDL 1.8 serializer for the trace metadata hierarchy, including identifier escaping, environment escaping, variant keyword sanitization, type override publication, and contextual field-location lookup. Important symbols are `escape_tsdl_identifier()`, `variant_tsdl_keyword_sanitizer`, `tsdl_field_visitor`, `tsdl_trace_environment_visitor`, `trace_class_visitor`, `type_overrider::publish/type`, and `_lookup_field_type()`; dependencies include the full trace type system, visitors, UUID formatting, scope-exit, and exception utilities. Integration role: converts internal trace-class/stream/event descriptions into metadata fragments consumable by CTF readers. Risks/study notes: compatibility hacks intentionally preserve leading underscores for many identifiers; unsupported/invalid structures throw, not return errors; variant sanitization depends on field-location correctness and exact mapping-range matching.
