# Research: sources/systemtap/python/HelperSDT/_HelperSDT.c

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/python/HelperSDT/_HelperSDT.c`
- Purpose: CPython extension that bridges Python tracing events to SystemTap SDT probes.
- Important symbols: `trace_callback()`, `HelperSDT_methods`, module init (`PyInit__HelperSDT`/`init_HelperSDT`), provider names `HelperSDT2`/`HelperSDT3`, and `STAP_PROBE*` call sites for `PyTrace_CALL/EXCEPTION/LINE/RETURN` and `Init`.
- Dependencies: Python C API, `<sys/sdt.h>`, and a large set of Python internal/object headers; contains Python-version-specific dummy type instances and hand-copied internal structs, especially for Python 3.11 frame/dict internals.
- Integration role: emitted probes carry `module_name`, `key`, `frame_obj`, and `arg_obj`, allowing the rest of SystemTap’s Python tapset machinery to observe interpreter events with stable symbolic anchors in the shared library.
- Risks: this file is tightly bound to CPython internal layouts; the 3.11 support block copies private structures and includes `<python3.11/Python.h>`, so minor-version drift can break debug assumptions or compilation. Returning `NULL` on unknown trace events without setting an exception is also fragile for Python C API conventions.
- Study notes: the dummy globals are intentional debuginfo anchors so tapset helpers can resolve Python runtime layouts from this helper library instead of `libpython*`.
