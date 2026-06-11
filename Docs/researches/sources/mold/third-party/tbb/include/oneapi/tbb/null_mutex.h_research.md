# Research: sources/mold/third-party/tbb/include/oneapi/tbb/null_mutex.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/null_mutex.h`

Purpose: no-op mutex type for template substitution where locking overhead should be compiled out.

Important symbols/configuration:
- `null_mutex` with nested `scoped_lock`.
- All operations are trivial success/no-op.
- Traits: `is_rw_mutex = false`, `is_recursive_mutex = true`, `is_fair_mutex = true`.

Dependencies/integration:
- Included by generic components that are templated on mutex type; for example some flow-graph caches can be instantiated with null locking.

Risks:
- Provides no synchronization at all; using it in truly concurrent code is only safe when higher-level invariants eliminate races.
- Trait values advertise permissive capabilities even though there is no real enforcement.

Study notes:
- Its purpose is policy substitution, not a debugging stub.
- The nested `scoped_lock` matches the interface shape expected by generic lock wrappers.
