# Research: sources/perfetto/src/android_sdk/java/test/BUILD.gn

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/test/BUILD.gn`
Defines Java test library/app/instrumentation test targets and a host-only proto codegen action. `perfetto_test_java_protos` runs `run_java_protoc.py` over selected proto roots and emits only a stamp because generated Java filenames vary. Integration role: wires both device instrumentation and host test environments. Risk: host tooling depends on the exact proto root list and external `protoc` path logic.
