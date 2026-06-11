# Research: sources/sysprof/src/libsysprof/sysprof-symbol.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbol.h`
- Public API for `SysprofSymbol` and `SysprofSymbolKind`, with exported getters, hashing/equality, and tooltip duplication.
- Important configuration surface: public enum values include root/process/thread/context-switch/user/kernel/unwindable; `SYSPROF_AVAILABLE_IN_ALL` marks ABI-exported surface.
- Study note: this is the stable library boundary, while construction and internal flags remain private in `sysprof-symbol-private.h`.
