# Research: sources/sysprof/src/sysprof/sysprof-sampled-model.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-sampled-model.c`
Purpose: `SysprofSampledModel` is a `GListModel` adapter that caps visible item count and samples positions from a larger backing model.
Important symbols/configuration: `max_items`, `real_n_items`, `model`; `get_n_items()` returns `MIN(max_items, real_n_items)`; `get_item()` maps sampled index to original index with proportional scaling; `items-changed` on the source is collapsed into a full-range `g_list_model_items_changed()` on the wrapper.
Dependencies/integration: Depends on `gio` list-model APIs and is intended for UI consumers that need a bounded model size without copying data.
Risks/study notes: Sampling is positional and lossy, not stable across source mutations; `sysprof_sampled_model_new()` unrefs the passed `model`, so callers must treat it as transfer-full despite the signature not documenting that clearly; change propagation always invalidates the whole sampled range.
