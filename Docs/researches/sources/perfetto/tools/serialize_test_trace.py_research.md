# Research: sources/perfetto/tools/serialize_test_trace.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/serialize_test_trace.py`
- Purpose: serializes human-authored test traces (`.py` or `.textproto`) into binary trace bytes on stdout.
- Important symbols/config: mutually exclusive `--out` vs `--descriptor`; default extension descriptors are derived from generated files under `out/.../gen/protos/...`; dispatches to `serialize_python_trace` or `serialize_textproto_trace`.
- Dependencies/integration: depends on generator helpers from `python.generators.diff_tests.utils` and on generated descriptor artifacts from a prior build.
- Risks/study notes: argument contract is strict and enforced with a runtime exception; descriptor-path defaults are convention-heavy; unsupported input extensions hard-fail.
