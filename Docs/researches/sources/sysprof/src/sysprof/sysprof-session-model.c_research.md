# Research: sources/sysprof/src/sysprof/sysprof-session-model.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-session-model.c`
Purpose: `GListModel` wrapper that only exposes items when both a source model and session are set, wrapping each source item in `SysprofSessionModelItem`.
Important symbols/configuration: Fields `model`, `model_signals`, `session`; `get_n_items()` returns zero if session is absent; `items-changed` from the source is forwarded only when the current target model and session are valid.
Dependencies/integration: Bridges ordinary document models into session-aware UI/model code.
Risks/study notes: `get_item_type()` reports `G_TYPE_OBJECT` rather than the concrete wrapper type; each `get_item()` allocates a new wrapper object, so repeated access is not identity-stable.
