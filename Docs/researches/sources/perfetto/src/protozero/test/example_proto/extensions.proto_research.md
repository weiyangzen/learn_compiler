# Research: sources/perfetto/src/protozero/test/example_proto/extensions.proto

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/example_proto/extensions.proto`
Purpose: schema fixture for extension and wire-compatibility tests.

- Important symbols: `RealFakeEvent` with `extensions 10 to 99`, payload messages `SystemA`/`SystemB`, extension holder `BrowserExtension`, compatibility mirror `LegacyFakeEvent`.
- Dependencies: proto2 syntax and extension support.
- Integration role: drives tests that validate protozero’s extension encoding and compatibility between split extension-based layouts and legacy inline fields.
- Risks: extensions are proto2-only and depend on field-number stability (`10`, `11`); any renumbering breaks compatibility guarantees under test.
- Study notes: `BrowserExtension` exists mainly for naming; the actual extended wire target is `RealFakeEvent`.
