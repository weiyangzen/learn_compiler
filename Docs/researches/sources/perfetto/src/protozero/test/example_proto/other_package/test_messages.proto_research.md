# Research: sources/perfetto/src/protozero/test/example_proto/other_package/test_messages.proto

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/example_proto/other_package/test_messages.proto`
Purpose: cross-package schema fixture in a non-`protozero.test.protos` namespace.

- Important symbols: package `other_package`, top-level enum `Enum`, message `Message`, nested message `NestedMessage`, nested enum `NestedEnum`.
- Dependencies: proto2 only.
- Integration role: exercises fully qualified type references and generated naming for foreign packages in both cppgen and protozero tests.
- Risks: package name collisions or generator namespace bugs would show up here.
- Study notes: enum values intentionally differ from the subpackage variant, so tests can detect wrong package resolution.
