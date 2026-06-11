# Research: sources/systemtap/runtime/common_probe_context.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/common_probe_context.h`
Template fragment for generated `struct context`, defining core probe execution state, optional fields by feature macros, register pointers, per-probe union state, unwind buffers, backtrace storage, and DWARF source caches. It is central integration glue between translator-generated handlers and runtime helpers; risk is very high layout sensitivity because comments already note manual initialization coupling in translator code and many conditional fields alter ABI/layout.
