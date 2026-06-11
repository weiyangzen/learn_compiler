# Research: sources/sysprof/src/sysprof/sysprof-sampled-model.h

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-sampled-model.h`
Purpose: Public API for the sampled list-model wrapper.
Important symbols/configuration: Exposes constructor plus `model` and `max-items` accessors; declared as a final `GObject` implementing `GListModel`.
Dependencies/integration: Consumers use it where a normal `GListModel` is accepted.
Risks/study notes: Header does not document ownership transfer semantics of `sysprof_sampled_model_new()`.
