# Research: sources/perfetto/src/protovm/test/parser_unittest.cc

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/parser_unittest.cc`
- Purpose: verifies parser control flow, cursor selection semantics, nested instruction behavior, and abort-level handling.
- Key symbols: uses `SamplePrograms` to generate VM bytecode and `MockExecutor` expectations to assert call ordering and propagation of `Ok/Error/Abort`.
- Dependencies/integration: lightly integrates with real `RoCursor` only when testing repeated iteration semantics; otherwise isolated through mocked executor.
- Risks/study notes: tests confirm default abort level is break-outer, repeated-field nested instructions run once per element, and parser treats certain select failures as ordinary errors rather than aborts.
