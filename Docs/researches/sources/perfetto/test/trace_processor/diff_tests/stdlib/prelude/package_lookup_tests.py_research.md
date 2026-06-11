# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/package_lookup_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/prelude/package_lookup_tests.py`
- Purpose/integration: tests `package_lookup(uid)` against a synthetic `packages_list` packet, covering system UID naming, shared UID preference rules, multi-user UID normalization, unknown UID fallback, and NULL handling.
- Risks/study notes: preferred-package selection is part of the contract here (`gms` over `gsf`, app package over provider); this is policy-heavy logic, not just lookup presence.
