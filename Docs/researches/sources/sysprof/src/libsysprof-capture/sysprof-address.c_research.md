# Research: sources/sysprof/src/libsysprof-capture/sysprof-address.c

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-address.c`
- Purpose: maps sentinel perf addresses to `SysprofAddressContext` enum values and human-readable labels.
- Key symbols/config: `sysprof_address_is_context_switch()` checks for hypervisor/kernel/user/guest markers; `sysprof_address_context_to_string()` returns banner-like strings.
- Dependencies/integration: Linux perf header or fallback constants; used by higher-level code interpreting sampled stacks and context-switch boundaries.
- Risks/study notes: only special sentinel values are recognized; everything else is treated as a normal address.
