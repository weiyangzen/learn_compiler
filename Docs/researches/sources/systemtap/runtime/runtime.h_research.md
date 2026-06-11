# Research: sources/systemtap/runtime/runtime.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/runtime.h`
Top-level runtime header declaring context-management entry points before pulling in target-specific runtime headers. Key items are `_stp_runtime_contexts_alloc/free`, `_stp_runtime_get_data_index`, context getters/putters, `addr-map.h`, environment dispatch to `linux/runtime.h` or `dyninst/runtime.h`, and the compatibility definition of `__counted_by`. Integration role is umbrella runtime API plus compiler/UBSAN compatibility; risk is mostly build-configuration coupling.
