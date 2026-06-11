# Research: sources/perfetto/ui/src/chrome_extension/consumer_port_types.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/consumer_port_types.ts`
Declares message/response interfaces shared over the Chrome runtime port and a few type guards. `Typed`, `hasProperty()`, `isTyped()`, response interfaces, and `is*Response()` helpers are the main exports. Risk is minor, though it uses direct `hasOwnProperty` on arbitrary objects.
