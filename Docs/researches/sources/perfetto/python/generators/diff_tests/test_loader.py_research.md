# Research: sources/perfetto/python/generators/diff_tests/test_loader.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/diff_tests/test_loader.py`
Purpose: discovers diff tests via `include_index`, filters by name/module availability, resolves file paths, and converts blueprints into concrete `TestCase` objects.

Important symbols/configuration: `discover_and_load_tests()` is the main entrypoint; `_validate_test()` enforces module dependencies; `_get_*` helpers map `Path` vs `DataPath` and load expected outputs from disk or inline blueprint content.

Dependencies/integration: dynamic import of `include_index.fetch_all_diff_tests`, heavy use of blueprint type predicates from `testing.py`, returns `DiscoveredTests` from `models.py`.

Risks/study notes: it mutates `sys.path` temporarily for discovery, which is simple but global. Missing files raise `AssertionError`, so repository layout issues fail hard. Structured query support adds separate spec file/textproto resolution paths.
