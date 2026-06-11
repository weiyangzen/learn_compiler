# Research: sources/perfetto/ui/src/bigtrace/pages/endpoint_input.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/bigtrace/pages/endpoint_input.ts`
Renders the backend endpoint control row for settings. `renderEndpointControl()` binds a `Setting<unknown>` to `TextInput`, writes through on each DOM `oninput`, and conditionally shows a reload button when `endpointStorage.isReloadRequired()` is true. It is tightly coupled to cached endpoint consumers; study note: endpoint changes do not hot-swap all clients, so reload is part of the contract.
