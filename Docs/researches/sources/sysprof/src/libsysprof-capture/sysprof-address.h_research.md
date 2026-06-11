# Research: sources/sysprof/src/libsysprof-capture/sysprof-address.h

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-address.h`
- Purpose: public address/context API for capture consumers.
- Key symbols/config: `typedef uint64_t SysprofAddress`; `SysprofAddressContext` enum; exported helpers for context detection/stringification; inline `sysprof_address_compare()`.
- Dependencies/integration: uses public Sysprof visibility/version macros; compile-time assert ensures address type can hold a pointer.
- Risks/study notes: public ABI surface, so enum/value stability matters; GI scanner exclusions avoid exposing internal inline/assert details.
