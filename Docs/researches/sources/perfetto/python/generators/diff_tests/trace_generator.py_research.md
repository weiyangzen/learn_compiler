# Research: sources/perfetto/python/generators/diff_tests/trace_generator.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/trace_generator.py`
Purpose: synthesizes concrete trace files for tests from textproto, Python generators, inline raw text, or synthetic simpleperf records, and can rewrite traces with `TraceInjector`.

Important symbols/configuration: `TraceGenerator` methods serialize Perfetto textproto traces, execute Python trace generators, and encode the simpleperf framing format (`SIMPLEPERF` magic, version, length-delimited `Record`s). `generate_trace_file()` chooses the strategy based on `DiffTestBlueprint`. `modify_trace()` reparses a protobuf trace, mutates packets, and reserializes.

Dependencies/integration: uses `ProtoManager`, `google.protobuf.text_format`, and blueprint types from `testing.py`. The simpleperf path intentionally switches to a dedicated descriptor instead of general Perfetto extensions.

Risks/study notes: non-protobuf raw traces are just written as text, so later `modify_trace()` can fail if applied to non-protobuf inputs. `serialize_python_trace()` broadens `PYTHONPATH` and spawns a separate process group to isolate Ctrl+C behavior. Temporary files are created with `delete=False` for Windows compatibility.
