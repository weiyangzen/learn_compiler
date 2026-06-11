# Research: sources/lttng-tools/extras/bindings/swig/python/lttng.i.in

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/bindings/swig/python/lttng.i.in`
SWIG interface template exposing a Python API over `lttng/lttng.h`, with manual enum/struct mirrors, typemaps for list-returning APIs, Python helper wrappers, and Python-side `Handle` logic. Important symbols include renamed constants like `DOMAIN_KERNEL`, wrappers like `list_sessions()`/`enable_event()`, and `%extend`-based `__repr__` methods for `Domain`, `Event`, `Channel`, and `Session`. High-risk areas are ABI drift because enums/structs are duplicated “by hand”, Python 2/3 compatibility assumptions, use of static buffers in `__repr__`, and visible wrapper inconsistencies such as the `list_sessions` tuple/padding mismatch and Python helper typos (`paddinf`, `ctx.type` vs underlying `ctx` field expectations).
