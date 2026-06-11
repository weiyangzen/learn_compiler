# Research: sources/perfetto/python/perfetto/trace_processor/protos.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/perfetto/trace_processor/protos.py`
Purpose: dynamic protobuf class factory for all RPC and metric/summary message types used by the Python bindings.

Important symbols/configuration: `ProtoFactory` loads `trace_processor.descriptor` and `metrics.descriptor` into a `DescriptorPool`, then materializes message classes with `message_factory.GetMessageClass` or legacy `GetPrototype`.

Dependencies/integration: depends on `PlatformDelegate.get_resource()` for descriptor bytes and on `google.protobuf` runtime APIs. All RPC client code uses these generated-at-runtime message classes instead of checked-in Python stubs.

Risks/study notes: correctness depends on the packaged `.descriptor` files matching the backend binary. There is an explicit compatibility branch for old protobuf runtimes in AOSP.
