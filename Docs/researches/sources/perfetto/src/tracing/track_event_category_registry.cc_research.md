# Research: sources/perfetto/src/tracing/track_event_category_registry.cc

Source group: `group-007560-310db60e814e`
Grouped report: `Docs/researches/groups/group-007560-310db60e814e_research.md`

## `sources/perfetto/src/tracing/track_event_category_registry.cc`
Implements dynamic-category normalization and per-instance category enable bits. `Category::FromDynamicCategory` tags `disabled-by-default-*` as `"slow"`, while `TrackEventCategoryRegistry::{Enable,Disable}CategoryForInstance` update atomic bitmasks with release ordering; this is low-level category gating infrastructure.
