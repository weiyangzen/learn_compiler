# Research: sources/perfetto/test/trace_processor/diff_tests/parser/ufs/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/ufs/tests.py`
- Purpose: parser tests for UFS command accounting and per-tag slice creation.
- Important symbols: counter track `io.ufs.command.count` and slice tracks matching `io.ufs.command.tag*`.
- Dependencies/integration: validates that low-level UFS events become both counters and named slices.
- Risks/study notes: small but specific; command name rendering includes decorations like `(GID=0x16)`.
