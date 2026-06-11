# Research: sources/perfetto/ui/src/widgets/popup.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/popup.ts`
- Purpose: general popup/portal component with controlled and uncontrolled modes, context-menu mode, cursor-relative positioning, grouping semantics, and Popper integration.
- Key symbols: `PopupPosition` enum mirrors Popper placements; `PopupAttrs` exposes control over closing, matching width, offsets, grouping, context menus, and mount callbacks; static classes `POPUP_GROUP_CLASS` and `DISMISS_POPUP_GROUP_CLASS` drive nested-close behavior.
- Dependencies/integration: uses `Portal`, Popper `createPopper`, DOM helpers `findRef`/`isOrContains`/`toHTMLElement`, `assertExists`, `ExtendedModifiers`; `PopupMultiSelect`, menus, and other widgets build on it.
- Important implementation: uncontrolled mode rewrites trigger click/contextmenu handlers; `createOrUpdatePopper()` installs custom `sameWidth` and `hideOnInvisible` modifiers and supports virtual cursor anchors.
- Risks/study notes: `renderTrigger()` mutates `trigger.attrs`, which is convenient but intrusive; controlled mode requires caller-managed open/close logic; document-level listeners are installed per open popup; visibility fallback logic uses viewport containment and may differ from true CSS visibility semantics.
