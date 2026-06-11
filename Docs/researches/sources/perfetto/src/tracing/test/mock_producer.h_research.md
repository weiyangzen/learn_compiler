# Research: sources/perfetto/src/tracing/test/mock_producer.h

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/test/mock_producer.h`
Declares the reusable producer gMock wrapper and its state bookkeeping (`EnabledDataSource`). Integration role is simplifying service tests that need producer lifecycle control, trace writer creation, and flush orchestration without reimplementing `Producer`.
