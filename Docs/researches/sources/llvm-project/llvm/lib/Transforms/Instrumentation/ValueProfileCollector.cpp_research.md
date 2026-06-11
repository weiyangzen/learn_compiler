# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfileCollector.cpp

Source group: `group-006669-9889db2975eb`
Grouped report: `Docs/researches/groups/group-006669-9889db2975eb_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfileCollector.cpp`
- Purpose: small plugin-dispatch implementation for value-profile candidate collection.
- Important symbols/config: `PluginChain` recursively instantiates plugins from `VP_PLUGIN_LIST`; `ValueProfileCollectorImpl` is just `PluginChainFinal`.
- Dependencies/integration: depends on `ValueProfilePlugins.inc` for registered collectors and `InstrProfValueKind` to dispatch by profile kind.
- Risks/study notes: plugin ordering is compile-time macro order; `get` appends into caller-owned vectors, so duplicate candidates or overlapping plugins are possible unless plugins self-police.
