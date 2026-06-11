# Research: sources/perfetto/ui/src/widgets/text_paragraph.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/text_paragraph.ts`
- Purpose: render plain text paragraphs with optional whitespace compression, plus a simple multi-paragraph wrapper.
- Key symbols: `TextParagraphAttrs {text, compressSpace?}`; `MultiParagraphTextAttrs {className?}`.
- Dependencies/integration: only uses `classNames`.
- Risks/study notes: default `compressSpace=true` aggressively collapses repeated whitespace via regex before rendering; despite importing `classNames`, `TextParagraph` itself does not use it.
