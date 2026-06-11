# Research: sources/perfetto/ui/src/widgets/button.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/button.ts`
- Purpose: flexible Mithril button abstraction supporting icon-only or labeled buttons, intents/variants, tooltips, popup-dismiss semantics, and loading visuals.
- Key symbols: `ButtonVariant`, `ButtonAttrs` union (`LabelButtonAttrs | IconButtonAttrs`), `Button.view()`, `renderIcon()`, `classForVariant()`, plus `ButtonBar` and `ButtonGroup`.
- Dependencies/integration: imports `Icon`, `Tooltip`, `Popup.DISMISS_POPUP_GROUP_CLASS`, `classForIntent`, `isEmptyVnodes`, and `assertUnreachable`; styling comes from `button.scss`.
- Risks/study: tooltip wrapping changes DOM shape around the button; `type` defaults to `'button'` to avoid form submission, and the comment contains a typo (`'buton'`) but code is correct.
