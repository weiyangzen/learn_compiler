# Research: sources/perfetto/src/protozero/test/example_proto/library.proto

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/protozero/test/example_proto/library.proto`
Purpose: import/public-import fixture and shared message definition.

- Important symbols: `TransgalacticMessage`, nested enum `MessageType`, public import of `library_internals/galaxies.proto`.
- Dependencies: `Galaxy` enum from a publicly imported proto.
- Integration role: tests whether generated headers propagate public imports correctly and whether nested enum references survive across files.
- Risks: public-import chains are build-generator sensitive; broken include generation would surface in downstream compilation/tests.
- Study notes: no fields actually use `TrickyPublicImport`, but the import chain reaches it via `galaxies.proto`.
