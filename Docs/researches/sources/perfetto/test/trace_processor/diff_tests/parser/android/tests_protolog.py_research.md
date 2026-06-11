# Research: sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_protolog.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/android/tests_protolog.py`
Purpose: parser tests for ProtoLog message reconstruction and packet-loss handling. Important symbols: table `protolog` with columns `level`, `tag`, `message`, `location`, `stacktrace`; fixtures `protolog.textproto` and `protolog_packet_loss.textproto`. Dependencies/integration: verifies interned-string resolution, numeric formatting, percent escaping, and continued parsing after loss. Risks/study notes: output strings are strict goldens, so formatter behavior is part of the contract.
