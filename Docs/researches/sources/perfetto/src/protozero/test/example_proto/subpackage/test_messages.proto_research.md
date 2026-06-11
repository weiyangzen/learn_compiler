# Research: sources/perfetto/src/protozero/test/example_proto/subpackage/test_messages.proto

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/example_proto/subpackage/test_messages.proto`
Purpose: same structural fixture as the other-package schema, but under a nested protozero package.

- Important symbols: package `protozero.test.protos.subpackage`, `Enum`, `Message`, `Message.NestedMessage`, `Message.NestedEnum`.
- Dependencies: proto2.
- Integration role: validates codegen for nested packages and relative references like `subpackage.Message`.
- Risks: generated symbol spelling differs between protobuf/protozero APIs; tests rely on consistent mapping.
- Study notes: paired with `other_package/test_messages.proto` to check both relative and fully-qualified references.
