# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/util.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/util.py`
Purpose: helper utilities for tests and codegen. It provides in-memory TU creation (`get_tu()`), recursive cursor search (`get_cursor()`, `get_cursors()`), the `log_entity` decorator, and small helpers for macro-body inspection and C float literal parsing.

Important symbols: `_c_literal_regex` plus `from_c_float_literal()` reduce token strings to normalized numeric text; `contains_undefined_identifier()` and `body_is_all_string_tokens()` help downstream macro emission policy. `ADict` gives dict-backed attribute access for generated namespaces.

Integration/risk: this module is imported both by handlers and tests, so behavior changes affect logging, namespace ergonomics, and literal recognition. Study note: `token_is_string()` assumes iterable tokens with matching delimiters, so macro string token detection is intentionally heuristic.
