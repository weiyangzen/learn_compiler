# Research: sources/sysprof/src/libsysprof/sysprof-symbolizer.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbolizer.h`
- Minimal public abstract-type header for `SysprofSymbolizer`, exposing only type macros and `get_type()`.
- ABI surface is intentionally narrow; construction and method dispatch stay private, limiting public subclassing surface.
- Study note: `G_DEFINE_AUTOPTR_CLEANUP_FUNC` makes it convenient in internal/tests code without exposing operational API here.
