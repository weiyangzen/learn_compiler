# Research: sources/lttng-ust/m4/ae_config_feature.m4

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/m4/ae_config_feature.m4`
Purpose: autoconf macro suite for tri-state feature flags. Important macros are `AE_FEATURE_DEFAULT_ENABLE/DISABLE`, `AE_FEATURE_ENABLE/DISABLE`, predicate helpers like `AE_IF_FEATURE_ENABLED` and `AE_IS_FEATURE_ENABLED`, and the main `AE_FEATURE(...)` wrapper around `AC_ARG_ENABLE`. Integration role is configure-time policy/control over optional features; risks are subtle M4/shell interactions and the note that override macros must be placed before the corresponding `AE_FEATURE` for the enabled/disabled actions to fire as intended.
