# Research: sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/counter_mipmap_operator.h

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/counter_mipmap_operator/counter_mipmap_operator.h`
Declares the module contract: `Counter`, `Agg`, persistent `State`, per-connection `Context`, cursor buffers, SQLite entrypoints, and transaction/savepoint forwarding via `ModuleStateManager`. Study note: the comments define the intended SQL semantics and complexity target, and `kType = kCreateOnly` means this is not an eponymous table function but a stateful virtual table instance.
