# Research: sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/library.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/ctypeslib/library.py`
Purpose: dynamic library loader/symbol enumerator abstraction. `LibraryMeta.__call__()` chooses `WinDLL`, `CDLL`, or a custom `Library` instance backed by `nm`, and `Library._get_symbols()` records exported symbol names to addresses.

Important symbols: `LibraryMeta`, `Library.__getattr__`, and `__symbols`. On Unix, if a concrete path exists and `mode != RTLD_GLOBAL`, it shells out to `nm --dynamic --defined-only`.

Integration/risk: used by tests/codegen to bind parsed functions to real shared libraries when available. Risks include dependence on external `nm`, Darwin special casing, symbol-kind filtering (`T/D/G/R/S` only), and returning addresses as strings rather than callable handles.
