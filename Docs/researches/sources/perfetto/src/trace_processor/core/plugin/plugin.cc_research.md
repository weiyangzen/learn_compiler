# Research: sources/perfetto/src/trace_processor/core/plugin/plugin.cc

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/plugin/plugin.cc`
Purpose: runtime implementation of plugin registration discovery and dependency ordering. A global intrusive linked list head `g_plugin_head` accumulates `PluginRegistration` instances created by static initializers; `BuildPluginSet()` collects them, verifies dependencies exist, performs Kahn topological sort, resolves dependency indices into sorted positions, and returns a cached `PluginSet`. `PluginBase` virtuals default to no-ops, while `GetPluginSet()` memoizes the sorted result in `base::NoDestructor`.

Dependencies: `plugin.h`, `FlatHashMap`, logging/assertion facilities, and standard containers. Integration role: this is the one-time bootstrapping path that converts per-translation-unit plugin registrations into an ordered factory plan consumable by `TraceProcessorImpl`. Risks: static-registration order is intentionally ignored, but registration still depends on global constructors running; dependency cycles or missing deps crash via `PERFETTO_CHECK`, not recoverable status. Study notes: the sorted `dep_indices` are pre-resolved, so later plugin instantiation can avoid repeated id lookups.
