# Research: sources/perfetto/src/profiling/memory/system_property.cc

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/system_property.cc`
- Purpose: implements reference-counted Android system-property toggling for heapprofd startup profiling.
- Important symbols/config: RAII `SystemProperties::Handle`, `SetProperty`, `SetAll`, `UnsetProperty`, `UnsetAll`, `ResetHeapprofdProperties`, `SetAndroidProperty`.
- Dependencies/integration: uses Android `__system_property_*` APIs when available; integrates with bionic startup-profiling flags like `heapprofd.enable` and `heapprofd.enable.<process>`.
- Risks/study notes: `SetProperty` appears to check `properties_.size() == 1 || alls_ == 0` after inserting the first specific property would have been more typical than checking before `emplace`; property reset intentionally preserves `heapprofd.userdebug.mode`.
