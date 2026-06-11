# Research: sources/perfetto/ui/src/core/plugin_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/plugin_manager.ts`
- Purpose: plugin registry, enablement, activation ordering, trace-load instantiation, and plugin-scoped proxying.
- Important symbols/config: `PluginWrapper`, `registerPlugin`, `activatePlugins`, `onTraceLoad`, `sortPluginsTopologically`, proxy helpers (`createAppProxy`, `createTraceProxy`, `createPagesProxy`, `createSettingsProxy`).
- Dependencies/integration: ties together feature flags, plugin dependencies, `AppImpl`/`TraceImpl`, pages/settings/tracks registration, route args, and trace opener args.
- Risks/study notes: topological sort detects dependency cycles via `visiting`. `activatePlugins()` only activates enabled/overridden plugins, but dependency traversal pulls required wrappers regardless of explicit flag state, matching the “transitively active” comment. Route arg extraction uses a regex built from `pluginId` without escaping regex metacharacters.
