# Research: sources/perfetto/src/protovm/test/mock_executor.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/test/mock_executor.h`
- Purpose: gMock seam for parser tests.
- Key symbols: mocks every virtual `Executor` method, including overloaded `IterateRepeatedField`.
- Dependencies/integration: enables parser unit tests to verify control flow and abort behavior without using real cursors/mutation logic.
- Risks/study notes: overloaded mocks require careful matcher typing, visible in tests via `testing::An<RoCursor*>()` and `RwProto::Cursor*`.
