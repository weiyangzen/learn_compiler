# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_module.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_module.h`
Purpose: declares the `WinscopeModule` proto importer and its owned parser subcomponents. Important members are the embedded `winscope::WinscopeContext`, `ProtoToArgsParser`, and parser instances for SurfaceFlinger, shell transitions, protolog, Android input, viewcapture, and windowmanager. Integration role is to keep parser state alive across packet parsing. Risks/study: the class lives in `perfetto::trace_processor` while many owned parsers live under `winscope`, so namespace boundaries are a useful study point when tracing call flow.
