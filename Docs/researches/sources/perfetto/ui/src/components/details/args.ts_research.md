# Research: sources/perfetto/ui/src/components/details/args.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/details/args.ts`
Recursive renderer for structured arg dictionaries. Key exports are `renderArguments()` and `hasArgs()`, with internal handling for arrays, nested objects, context-menu key copying, and URL auto-linking. Risks: rendering assumes arg trees are reasonably small, and key paths are string-built for copy/use rather than strongly modeled.
