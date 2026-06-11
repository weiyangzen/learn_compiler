# Research: sources/perfetto/ui/src/frontend/trace_share_utils.ts

Source group: `group-007584-85d2e422580a`
Grouped report: `Docs/researches/groups/group-007584-85d2e422580a_research.md`

## `sources/perfetto/ui/src/frontend/trace_share_utils.ts`
- Purpose: decides whether/how a trace can be shared, generating full permalinks or placeholder-substituted state-only links.
- Key symbols: `isShareable()`, `STATE_HASH_PLACEHOLDER`, `shareTrace()`.
- Dependencies/integration: uses `permalink.ts`, `AppImpl.instance.isInternalUser`, modal/copyable-link UI, and trace source URL semantics.
- Risks/study notes: sharing policy is intentionally stricter for externally opened traces; placeholder-based state injection is string replacement on the original URL.
