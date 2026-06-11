# Research: sources/lttng-tools/tests/regression/tools/channel/test_cli_legacy_channel_buffering_policies.py

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/regression/tools/channel/test_cli_legacy_channel_buffering_policies.py`
- CLI compatibility test ensuring legacy options (`--buffers-uid`, `--buffers-pid`, `--buffers-global`) still map to the same domain buffer types as the newer `--buffer-ownership=...` syntax.
- `do_test_cli_buffer_ownership()` creates two channels with the legacy/new spellings, then parses session MI XML to confirm shared domain membership and the expected `buffer_type`.
- Depends on `lttngtest`’s raw command runner and XML helpers; kernel coverage is gated on `run_kernel_tests()`.
- Risk/study note: assertions are tied to MI schema strings like `PER_UID`/`GLOBAL`, and the helper also relies on module-global `tap` rather than explicit parameter passing.
