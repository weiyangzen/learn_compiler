# Research: sources/perfetto/ui/src/widgets/text_input.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/text_input.ts`
- Purpose: styled input component that can expose high-level string callbacks in addition to raw DOM events.
- Key symbols: `TextInputAttrs` extends HTML input attrs with `autofocus`, `leftIcon`, `onInput(value)`, `onChange(value)`.
- Dependencies/integration: wraps native `<input>` plus `Icon`; composes caller-provided raw `oninput`/`onchange` with string callbacks.
- Risks/study notes: `onChange` maps to native `change`, so it fires on blur/commit semantics rather than every keystroke; autofocus manually queries nested input in `oncreate`.
