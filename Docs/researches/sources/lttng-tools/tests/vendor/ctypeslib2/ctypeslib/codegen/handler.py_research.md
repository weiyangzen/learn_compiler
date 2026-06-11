# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/handler.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/codegen/handler.py`
Purpose: abstract base utilities for cursor/type handlers plus shared exceptions (`CursorKindException`, `InvalidDefinitionError`, `InvalidTranslationUnitException`, `DuplicateDefinitionException`). Core services are registry forwarding, comment/location attachment, name normalization, type classification, and default fallback dispatch.

Important symbols: `get_unique_name()` prefixes record/class names (`struct_`, `union_`, `class_`), handles anonymous declarations, and is central to stable codegen ordering and deduplication. `_make_unknown_name()` derives synthetic names for anonymous nested records; `__getattr__()` turns unknown handlers into logged `_do_nothing()` calls.

Dependencies/integration: expects a parser object exposing registration, `parse_cursor`, `parse_cursor_type`, and `ctypes` type metadata. Risks include name synthesis being highly policy-driven and dependent on libclang anonymous-node behavior; incorrect naming would ripple into registry collisions, ordering bugs, and broken generated references.
