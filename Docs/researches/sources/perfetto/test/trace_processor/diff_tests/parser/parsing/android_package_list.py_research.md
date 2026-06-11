# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_package_list.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/android_package_list.py`
Minimal synthetic package-list trace generator. It emits one package entry via `trace.add_package_list(1, 'com.my.pkg', 123, 456000)` and serializes the trace. Integration role is validating the `android_package_list` metric path, not generic tables. Risk is low; the file is intentionally tiny and only covers single-package happy path.
