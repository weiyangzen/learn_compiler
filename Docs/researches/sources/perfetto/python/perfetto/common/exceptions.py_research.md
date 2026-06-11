# Research: sources/perfetto/python/perfetto/common/exceptions.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/common/exceptions.py`
- Defines a single project-specific exception type, `PerfettoException`.
- Behavior is minimal: constructor forwards the message to `Exception`.
- Integration role: shared error type for Python helpers such as query-result reconstruction.
- Study note: this file is intentionally tiny; use it to distinguish library-level failures from generic Python exceptions.
