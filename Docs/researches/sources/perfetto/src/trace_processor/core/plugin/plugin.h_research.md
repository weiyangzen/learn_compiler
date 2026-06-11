# Research: sources/perfetto/src/trace_processor/core/plugin/plugin.h

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/plugin/plugin.h`
Purpose: defines the plugin framework’s public API and registration macro. `PluginTag<T>` gives each plugin type a unique runtime ID via a static-address token; `PluginBase` exposes lifecycle hooks for importers, dataframes, SQLite modules/functions, and timestamp bounds; `Plugin<Self, Deps...>` adds CRTP-based identity and typed dependency access. It also defines `PluginRegistration`, `PluginSet`, `GetPluginSet()`, and `PERFETTO_TP_REGISTER_PLUGIN`.

Dependencies: `registration.h`, `type_set.h`, and forward declarations for SQL/trace processor types. Integration role: this header is the extension contract for all plugins, enforcing compile-time dependency declaration and enabling runtime topological sort. Risks: the registration macro relies on global constructors and static storage; dependency lookup via `dependency<T>()` assumes `resolved_deps_` was populated in topological order matching `TypeSet<Deps...>`. Study notes: the comments explicitly describe the intended GN/link/runtime failure modes, which is useful for understanding why dependencies are template parameters rather than metadata strings.
