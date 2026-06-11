# Research: sources/perfetto/infra/perfetto.dev/src/gen_proto_reference.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/gen_proto_reference.js`
- Purpose: generate Markdown API/reference docs from protobuf schemas.
- Important symbols: `escapeCommentCommon()` strips `next id`/`TODO(...)` lines and converts `|x|` to code spans; `genType()` walks `protobufjs` reflection objects and emits headings/tables; `visited` deduplicates nested/resolved types; `resolvePath` handles root proto vs imported protos differently.
- Dependencies: `protobufjs`, `yargs`, Node `fs`/`path`.
- Integration role: build-time generator for `/docs/reference/...autogen` pages; special-cases `TraceConfig` links to a dedicated page instead of inlining its whole graph.
- Risks: global `visited` means one process invocation is single-document oriented; comment cleanup is heuristic; output only follows referenced subtypes, not every type in a file.
- Study notes: explicit anchors use fully-qualified proto names, which matches later markdown heading/link expectations.
