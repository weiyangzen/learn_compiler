# Research: sources/perfetto/src/tracing/trace_writer_base.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/trace_writer_base.cc`
Out-of-line destructor definition for `TraceWriterBase`. The comment matters: this must live in its own translation unit because the type belongs to a separate target (`src/public:common`), so it is partly about link/layout hygiene rather than behavior.
