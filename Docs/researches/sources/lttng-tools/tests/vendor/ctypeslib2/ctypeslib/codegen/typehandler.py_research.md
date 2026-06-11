# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/typehandler.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/typehandler.py`
Purpose: `TypeKind` counterpart to `cursorhandler.py`, translating libclang types into `typedesc` nodes. `parse_cursor_type()` dispatches by `TypeKind.name`; `init_fundamental_types()` installs shared handlers for builtin scalar kinds.

Important symbols: `_handle_fundamental_types()`, `POINTER()`, `_array_handler()`, `FUNCTIONPROTO()`, `FUNCTIONNOPROTO()`, `RECORD()`, and `UNEXPOSED()`. Pointer handling is especially important because it resolves forward declarations and falls back to a fake `FundamentalType('None', 1, 1)` on `InvalidDefinitionError`.

Dependencies/integration: relies on parser registry to reuse already-seen declarations and on `cursorhandler` to parse missing declaration cursors. Risks/study notes: unsupported `TypeKind`s are only listed in comments, not implemented; forward-declaration and invalid-definition recovery is intentionally lossy.
