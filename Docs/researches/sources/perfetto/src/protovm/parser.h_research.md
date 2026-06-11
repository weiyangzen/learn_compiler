# Research: sources/perfetto/src/protovm/parser.h

Source group: `group-007492-03040ec2307f`
Grouped report: `Docs/researches/groups/group-007492-03040ec2307f_research.md`

## `sources/perfetto/src/protovm/parser.h`
- Purpose: parser interface for running a program against a patch and mutable state.
- Key symbols: stores decoded `VmProgram`, mutable `Cursors`, and injected `Executor*`; private methods mirror instruction kinds.
- Dependencies/integration: central orchestration point between serialized VM bytecode and runtime cursor operations.
- Risks/study notes: parser is stateful per `Run`; caller must provide fresh src/dst for each execution.
