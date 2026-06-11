# Research: sources/llvm-project/llvm/utils/lit/lit/reports.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/reports.py`
Implements report writers for JSON, XUnit XML, LuCI ResultDB JSON, and Chrome time-trace JSON. Important types are `Report`, `JsonReport`, `XunitReport`, `ResultDBReport`, and `TimeTraceReport`; helpers include `by_suite_and_test_path`, `remove_invalid_xml_chars`, and `gen_resultdb_test_entry`. Risk: skipped/unexecuted filtering differs by format, and XML escaping/control-char stripping is easy to regress.
