# Research: sources/perfetto/ui/src/widgets/copyable_link.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/copyable_link.ts`
- Purpose: link-like control that copies a URL instead of navigating.
- Key symbols: `CopyableLinkAttrs`, `CopyableLink.view()`, and `Anchor` with `onclick` that `preventDefault()`s and calls `copyToClipboard(url)`.
- Dependencies/integration: built from `Anchor` and clipboard helper; optional `content_copy` icon.
- Risks/study: `target="_blank"` is set even though normal navigation is suppressed; copying is fire-and-forget with no completion/error feedback.
