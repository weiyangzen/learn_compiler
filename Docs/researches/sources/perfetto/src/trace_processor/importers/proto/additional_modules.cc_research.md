# Research: sources/perfetto/src/trace_processor/importers/proto/additional_modules.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/additional_modules.cc`
- Purpose: registers the non-minimal proto importer modules and special ftrace/ETW module pointers.
- Key logic: loads trace descriptor set into `descriptor_pool_`, instantiates module objects in `module_context->modules`, assigns `ftrace_module`/`etw_module`, and optionally enables `ProtoContentAnalyzer`.
- Dependencies/integration: hardwired dependency injection point between importer framework and feature modules.
- Risks/study notes: registration order matters for availability and descriptor pool readiness; modules are heap-allocated and owned by `module_context`.
