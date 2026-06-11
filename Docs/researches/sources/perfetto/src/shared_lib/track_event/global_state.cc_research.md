# Research: sources/perfetto/src/shared_lib/track_event/global_state.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/track_event/global_state.cc`
Purpose: singleton coordination for registered categories, active configs, callbacks, and descriptor generation. Key logic is `OnStart/OnStop`, `RegisterCategory/UnregisterCategory`, `CategorySetCallback`, and `GenerateDescriptorFromCategories`; integration role is global book-keeping bridging category registration and active datasource instances; risks/study notes: callbacks are invoked while holding the mutex, category iids monotonically increment, and pointer ownership remains external.
