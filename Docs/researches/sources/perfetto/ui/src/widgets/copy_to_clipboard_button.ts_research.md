# Research: sources/perfetto/ui/src/widgets/copy_to_clipboard_button.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/copy_to_clipboard_button.ts`
- Purpose: copy action button with loading/success state and optional label/tooltip.
- Key symbols: `CopyToClipboardButtonAttrs`, closure-scoped `ActionButtonHelper`, icon swap between `Icons.Copy` and `Icons.Check`, and async `onclick` that resolves `textToCopy`.
- Dependencies/integration: depends on `copyToClipboard`, `Button`, `isEmptyVnodes`, and semantic icon constants.
- Risks/study: inherits `ActionButtonHelper`’s exception-path weakness; as a factory function component, helper state is tied to the component instance returned by `CopyToClipboardButton()`.
