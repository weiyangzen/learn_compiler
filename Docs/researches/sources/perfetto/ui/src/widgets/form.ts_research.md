# Research: sources/perfetto/ui/src/widgets/form.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/form.ts`
- Purpose: opinionated form wrapper with standard buttons plus helper layout/label components.
- Key symbols: `FormAttrs`, `Form.view()`, `maybeDisableSubmitButton()`, and companion components `FormLabel`, `FormRow`, `FormGrid`, `FormSection`.
- Dependencies/integration: uses `Button`, `Popup.DISMISS_POPUP_GROUP_CLASS`, `Intent`, and `ButtonVariant`.
- Risks/study: `onCancel` exists in attrs/comments but is never wired to the cancel button; submit handling is button-click based rather than a dedicated form `onsubmit`, so Enter-key/native submission paths deserve verification.
