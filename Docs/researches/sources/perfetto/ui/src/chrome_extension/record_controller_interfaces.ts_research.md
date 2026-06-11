# Research: sources/perfetto/ui/src/chrome_extension/record_controller_interfaces.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/record_controller_interfaces.ts`
Defines the abstract RPC consumer-port contract used by extension tracing controllers. `RpcConsumerPort` standardizes `handleCommand()` plus response/error/status forwarding, and `Consumer` names the callbacks. It is a small architectural seam; risk is low.
