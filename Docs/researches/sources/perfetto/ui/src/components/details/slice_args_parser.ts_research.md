# Research: sources/perfetto/ui/src/components/details/slice_args_parser.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/details/slice_args_parser.ts`
Parses flat arg key paths like `foo.bar[0]` into tree or object structures. Main exports are `convertArgsToTree()` and `convertArgsToObject()`, with helpers for tokenizing keys, building nodes, and rejecting invalid mixed/object+value shapes during POJO conversion. Study note: tree conversion is intentionally more permissive than object conversion.
