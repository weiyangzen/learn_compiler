# Research: sources/sysprof/src/sysprof/sysprof-series.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-series.c`
Purpose: Generic abstract `GListModel` adapter that wraps a source model and optionally transforms items.
Important symbols/configuration: Implements `GListModel`; `get_item()` either returns source item directly or calls subclass `get_series_item`; `items-changed` from the source is forwarded after subclass hook runs; `title` and `model` are explicit-notify properties.
Dependencies/integration: Base class used by `SysprofTimeSeries` and likely other series wrappers.
Risks/study notes: `sysprof_series_items_changed_cb()` unconditionally calls `klass->items_changed`; subclasses must provide a valid handler or rely on the default no-op; `set_model()` emits full remove/add notifications when swapping models.
