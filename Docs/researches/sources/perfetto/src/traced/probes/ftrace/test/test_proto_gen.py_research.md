# Research: sources/perfetto/src/traced/probes/ftrace/test/test_proto_gen.py

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/test/test_proto_gen.py`
Purpose: smoke-test harness for the ftrace proto generator. It runs the generator on a format file, then invokes `protoc` against the generated proto into a temp directory.

Important symbols/configuration: strict `argv` contract is `ftrace_proto_gen`, `protoc`, `format`; `subprocess.check_call` is used for fail-fast behavior. Integration role: validates generator output is syntactically acceptable to `protoc`, not semantic runtime correctness.
