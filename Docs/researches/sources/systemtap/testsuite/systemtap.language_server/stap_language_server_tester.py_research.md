# Research: sources/systemtap/testsuite/systemtap.language_server/stap_language_server_tester.py

Source group: `group-007670-1b3865c7166f`
Grouped report: `Docs/researches/groups/group-007670-1b3865c7166f_research.md`

## `sources/systemtap/testsuite/systemtap.language_server/stap_language_server_tester.py`
Black-box Python `unittest` harness for `stap --language-server`. `Method` centralizes LSP method strings; `MockClient` owns JSON-RPC startup, `initialize`/`initialized`, fake document lifecycle, and full vs incremental completion requests; `ServerCompletionTests` and `ServerIntegrationTests` validate completion labels, sync semantics, shutdown/error behavior, and advertised server capabilities. Dependencies are `jsonrpc`, `subprocess`, env `TEST_PATH`/`TEST_C_FILE`, and an external `stap` binary; main risks are destructor-driven shutdown, hard-coded protocol/server metadata, filesystem-dependent completion cases, and assumptions about host paths and environment patching.
