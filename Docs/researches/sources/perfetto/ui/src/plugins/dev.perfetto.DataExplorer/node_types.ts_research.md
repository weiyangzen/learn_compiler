# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_types.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/node_types.ts`
- Purpose: shared UI type definitions for node modification panels and node detail panels.
- Important symbols/configuration: discriminated button union `NodeModifyButton` built from `IconButton` and `LabelButton`; `NodeModifyAttrs` organizes info content, ordered sections, and button placements at four corners; `NodeDetailsAttrs` is a simple content wrapper.
- Dependencies: Mithril `m.Children` and the local `ButtonVariant` type.
- Integration role: provides compile-time contracts for node-specific UI renderers, especially edit/info surfaces in the graph.
- Risks: purely type-level enforcement, so there is no runtime validation. The API surface is simple but layout-specific; adding new button zones or richer interaction states will require expanding these interfaces.
- Study notes: the `label?: never` vs `label: string` split is the main correctness feature here, preventing accidental mixed icon-only/label-only button shapes.
