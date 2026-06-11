# Research: sources/sysprof/src/libsysprof/sysprof-document-symbols.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-symbols.c`
Background symbolization pass that walks traceable frames, consults the configured `SysprofSymbolizer`, caches per-process and kernel symbols, and falls back to `"In File path+0xoffset"` names derived from mmaps. The lookup path deserves scrutiny: for context-switch marker addresses it parses `new_context` but returns `self->context_switches[context]`, which may or may not match the intended rendered marker semantics.
