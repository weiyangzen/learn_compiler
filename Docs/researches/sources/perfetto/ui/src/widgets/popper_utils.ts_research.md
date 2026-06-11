# Research: sources/perfetto/ui/src/widgets/popper_utils.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/popper_utils.ts`
- Purpose: type-only extension point for Popper modifiers used by popup/tooltip code.
- Key symbols: `CustomModifier` unions custom `'sameWidth'` and `'hideOnInvisible'`; `ExtendedModifiers` combines them with Popper’s `StrictModifiers`.
- Dependencies/integration: imported by `popup.ts` and `tooltip.ts` to make `createPopper` option typing accept local modifiers.
- Risks/study notes: runtime behavior is elsewhere; if modifier names diverge from implementations, TypeScript will not protect runtime semantics.
