# Research: sources/perfetto/ui/src/widgets/radio_group.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/radio_group.ts`
- Purpose: mutually exclusive button group supporting controlled and uncontrolled selection.
- Key symbols: `RadioGroupAttrs` (`initialValue`, `selectedValue`, `onValueChange`, `disabled`, `fillWidth`, `intent`); internal context `Provider`/`Consumer` shares selection state with `RadioGroup.Button`.
- Dependencies/integration: uses `createContext`, `classForIntent`, `classNames`, `Icon`; buttons render as `role="radio"` under `role="radiogroup"`.
- Risks/study notes: uncontrolled state is closure-local inside the component factory, so instance identity matters; keyboard handling supports Space/Enter activation but not arrow-key roving focus.
