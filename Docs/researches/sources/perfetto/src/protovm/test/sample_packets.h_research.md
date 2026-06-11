# Research: sources/perfetto/src/protovm/test/sample_packets.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/sample_packets.h`
- Purpose: factory helpers for representative patch/state payloads used across tests.
- Key symbols: builders for one/two-element `TraceEntry`, several `Patch` variants, and `PatchInconsistentWithIncrementalTraceProgram()` which intentionally encodes bad wire type data.
- Dependencies/integration: used by cursor, parser, and VM tests.
- Risks/study notes: the inconsistent patch is important for abort-path coverage because it makes `Element.id` bytes instead of scalar, matching parser expectations but violating wire-type assumptions.
