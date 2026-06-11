# Research: sources/lttng-tools/src/bin/lttng-sessiond/trace-class.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trace-class.cpp`
Implements core visitor dispatch for trace metadata classes: `trace_class::accept()` visits self then clock/stream children, and `trace_class_environment_visitor::visit(std::string)` adapts to the `const char *` overload. Integration role: base traversal logic reused by serializers and metadata exporters. Study note: environment visitation intentionally normalizes string storage types.
