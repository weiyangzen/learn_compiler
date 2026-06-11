# Research: sources/perfetto/ui/src/widgets/linear_progress.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/linear_progress.ts`
- Purpose: lightweight wrapper exposing progress-bar state as a component.
- Key symbols: `LinearProgressAttrs.state` and `LinearProgress.view()` which conditionally adds the animation class.
- Dependencies/integration: depends on `classNames`, `HTMLAttrs`, and `linear_progress.scss`.
- Risks/study: only supports `'none'` and `'indeterminate'`; there is no determinate percentage mode here.
