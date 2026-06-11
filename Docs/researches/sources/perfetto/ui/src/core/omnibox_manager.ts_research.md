# Research: sources/perfetto/ui/src/core/omnibox_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/omnibox_manager.ts`
- Purpose: central state machine for the omnibox: search, command entry, prompts, and plugin-registered modes.
- Important symbols/config: `OmniboxMode`, prompt overloads, `showStatusMessage`, `disablePrompts`, `registerMode`, `activateRegisteredMode`. Prompt resolution is always via `_pendingPrompt.resolve(...)`, including rejection as `undefined`.
- Dependencies/integration: uses `DisposableStack` for reversible state, `raf.scheduleFullRedraw()` for timed status expiry, and exposes state consumed by UI renderers.
- Risks/study notes: `showStatusMessage` replaces the entire message container so older timers only clear their own container, which avoids clobbering newer messages. Registered mode triggers must be one character. `disablePrompts()` is used during startup command execution to suppress interactive prompts.
