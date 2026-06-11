# Research: sources/perfetto/src/protozero/test/cppgen_conformance_unittest.cc

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/cppgen_conformance_unittest.cc`
Purpose: conformance suite for the generated C++ proto API against official protobuf-generated classes.

- Important symbols/helpers: templated `SetTestingFields`, `CheckTestingFields`; tests for encode/decode symmetry, nested messages, unknown-field preservation, default-presence semantics, packed repeated fields, and multi-package references.
- Dependencies: protozero generated `.gen.h` headers, official protobuf `.pb.h` headers, `message_handle.h`, `packed_repeated_fields.h`, gtest/gmock.
- Integration role: verifies the cppgen compiler emits ABI- and wire-compatible classes for scalar fields, enums, nesting, lazy/raw payloads, and package-qualified types.
- Risks: preservation tests rely on exact versioning behavior and enum numeric stability; if unknown-field retention or lazy-field handling changes, these tests should fail quickly.
- Study notes: this file is especially useful for understanding supported schema features in cppgen: negative enums, packed fields, unknown field passthrough, and cross-package symbol naming.
