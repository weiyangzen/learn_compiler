# Research: sources/sysprof/src/libsysprof/sysprof-multi-symbolizer.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-multi-symbolizer.c`
Purpose: composite symbolizer that chains multiple child symbolizers. Important symbols/config: `symbolizers` `GPtrArray`, `frozen` bit, `take()`, `prepare_async/finish`, `setup`, and `symbolize`; `setup()` freezes future mutation and forwards loader setup to all children; `symbolize()` returns first non-`NULL` result. Dependencies: `SysprofSymbolizer` private virtual methods, `GTask`, GLib arrays. Integration: orchestration layer for trying several symbol backends in order. Risks/study notes: child prepare failures are only logged and do not fail the aggregate prepare; ordering is insertion order, so caller choice controls precedence.
