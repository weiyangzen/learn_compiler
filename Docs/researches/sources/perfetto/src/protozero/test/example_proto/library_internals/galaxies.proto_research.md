# Research: sources/perfetto/src/protozero/test/example_proto/library_internals/galaxies.proto

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/example_proto/library_internals/galaxies.proto`
Purpose: defines a shared enum and extends the public-import chain.

- Important symbols: enum `Galaxy` with values `MILKY_WAY`, `ANDROMEDA`, `SUNFLOWER`; public import of `upper_import.proto`.
- Dependencies: proto2, `upper_import.proto`.
- Integration role: intermediate public-import hop used by `library.proto` and related conformance tests.
- Risks: enum numeric values are part of wire format; public import resolution must preserve visibility.
- Study notes: useful when tracing why `library.pbzero.h` is expected to expose types from `upper_import.proto`.
