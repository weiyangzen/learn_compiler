# Research: sources/perfetto/ui/src/widgets/stack.ts

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/stack.ts`
- Purpose: simple flex stack abstraction with helper child containers.
- Key symbols: `StackAttrs` (`orientation`, `fillHeight`, `spacing`, `wrap`, `inline`); `StackAuto`; `StackFixed`.
- Dependencies/integration: uses shared spacing helpers from `common`.
- Risks/study notes: styling semantics are intentionally thin; `StackAuto` and `StackFixed` rely on parent `.pf-stack` flex context to behave meaningfully.
