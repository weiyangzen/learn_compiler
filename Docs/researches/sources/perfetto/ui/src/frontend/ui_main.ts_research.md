# Research: sources/perfetto/ui/src/frontend/ui_main.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/ui_main.ts`
- Purpose: top-level mounted UI component for a trace/session, responsible for page title, layout assembly, loading indicator, modal layer, cookie consent, side panel, and optional status bar.
- Key symbols: `showStatusBarFlag`, `APP_TITLE`, `UiMain.view()`, `isSomethingLoading`.
- Dependencies/integration: pulls from `AppImpl.instance`, main sidebar/topbar/side panel/status bar components, legacy frontend `taskTracker`, and CSS constant initialization.
- Risks/study notes: the loading bar merges three signals: trace load, engine pending SQL, and legacy frontend tasks; because `UiMain` is remounted on trace/theme change, constructor side effects like `document.title` are per-trace.
