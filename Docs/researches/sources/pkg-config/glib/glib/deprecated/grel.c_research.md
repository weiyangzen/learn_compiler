# Research: sources/pkg-config/glib/glib/deprecated/grel.c

Source group: `group-007610-6a80f046e071`
Grouped report: `Docs/researches/groups/group-007610-6a80f046e071_research.md`

## `sources/pkg-config/glib/glib/deprecated/grel.c`
- Purpose: deprecated relation/tuple container implementing a tiny indexed table abstraction, documented as effectively limited to 2 fields.
- Important symbols: opaque `GRelation` with `all_tuples`, per-field `hashed_tuple_tables`, `count`; `GTuples` result storage via internal `GRealTuples`; tuple hashing/equality helpers only implement 2-field tuples (`tuple_hash_2`, `tuple_equal_2`); CRUD-like API via `g_relation_insert/select/delete/count/exists`.
- Dependencies: GLib hash tables, slices, strings, logging/assertions (`g_hash_table_*`, `g_slice_*`, `GString`, `g_log`, `g_assert`), variadic argument handling.
- Integration role: keeps historical database-like API alive; indexes are optional per field and must be created before inserts.
- Risks: implementation hard-fails for field counts other than 2 via `g_error`; comparisons are raw pointer identity, not deep equality; delete path leaves empty per-key hash tables (`FIXME`); selection copies tuple pointers into a flat buffer rather than returning live tuple objects.
- Study notes: `all_tuples` stores tuple pointers as both key and value; indexed lookups use a two-level hash table (`field value -> set of tuples`); destroy/free functions never free pointed-to payloads, only tuple containers.
