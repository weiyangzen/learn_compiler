# Research: sources/perfetto/ui/src/frontend/omnibox.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/omnibox.ts`
- Purpose: full omnibox UI/behavior layer for command mode, prompt mode, search mode, and registered custom modes.
- Key symbols: `Omnibox`, `OmniboxWidget`, `OmniboxOptionRow`, `fuzzyFilterCommands()`, `renderCommandOmnibox()`, `renderSearchOmnibox()`, recent-command heuristic with `RECENT_COMMANDS_LIMIT`, keyboard navigation/submit/close behavior.
- Dependencies/integration: heavily coupled to `AppImpl.instance.omnibox`, command registry, trace search manager, Mithril widgets (`Popup`, `Button`, `Chip`, `Tooltip`-style components), and topbar SCSS classes.
- Risks/study notes: outside-click listeners are manually managed and force redraws through `raf`; search only triggers at `value.length >= 4`; recent command history is session-local and unsaved; highlighted option scroll is DOM-driven.
