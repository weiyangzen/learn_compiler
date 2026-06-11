# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Ftrace/index.ts`
- Purpose: main Ftrace plugin wiring together persisted filter state, per-CPU tracks, the Ftrace explorer tab, and a command to show that tab.
- Important symbols:
  `VERSION = 1`, `DEFAULT_STATE`;
  store key `dev.perfetto.FtraceFilters`;
  tab URI `perfetto.FtraceRaw#FtraceEventsTab`;
  helper `getFtraceCpus`.
- Dependencies: Mithril, `TrackNode`, `Cpu`, `createFtraceTrack`, `FtraceExplorer`.
- Integration role: owns plugin state lifecycle and exposes both workspace tracks and a tabbed raw-event explorer.
- Risks:
  state migration only checks a `version` field and otherwise resets to defaults.
  `onExpand` auto-opens the tab once, coupling workspace interaction to tab behavior.
- Study notes: the CPU list comes from `ftrace_event JOIN cpu USING (ucpu)`; the tab cache stores counters and CPUs separately from persisted filter state.
