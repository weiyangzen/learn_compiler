# Research: sources/perfetto/src/trace_processor/plugins/symbolize/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/symbolize/BUILD.gn`
Purpose: build definition for the symbolization plugin. Important config: always builds stubs, but only pulls LLVM symbolizer deps when `enable_perfetto_llvm_symbolizer` is true. Integration role: keeps the plugin linkable in both symbolizer-enabled and disabled builds. Risk: callers must handle no-op registration in disabled builds.
