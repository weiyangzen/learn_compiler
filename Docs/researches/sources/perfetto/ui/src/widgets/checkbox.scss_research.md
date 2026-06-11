# Research: sources/perfetto/ui/src/widgets/checkbox.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/checkbox.scss`
- Purpose: custom styling for hidden-native checkbox and switch variants.
- Key symbols/config: `.pf-checkbox`, `.pf-checkbox__box--check`, `.pf-checkbox__box--switch`, SVG tick handling, and switch-thumb animation based on `$switch-slide-distance`.
- Dependencies/integration: class names match `Checkbox` markup in `checkbox.ts`; theme mixins provide focus and animation timing.
- Risks/study: native input is visually hidden but still the real control, so label/input DOM structure must stay intact for accessibility and state sync.
