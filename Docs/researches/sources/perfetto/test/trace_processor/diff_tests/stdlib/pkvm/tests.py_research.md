# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/pkvm/tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/pkvm/tests.py`
- Purpose/integration: covers `pkvm.hypervisor` by querying the base `pkvm_hypervisor_events` table and then joining back to `slices` with `EXTRACT_ARG` for reason-specific payloads like `host_hcall`, `host_smc`, and `host_mem_abort`.
- Risks/study notes: the exposed `slice_id` is a key integration hook; reason strings, nullable reasons, and arg key names are all contractually frozen by these tests.
