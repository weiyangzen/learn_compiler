# Research: sources/lttng-tools/m4/ax_config_feature.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_config_feature.m4`
Purpose: thin feature-toggle wrapper around `AC_ARG_ENABLE` plus `AC_DEFINE`. Symbols/config: `AX_CONFIG_FEATURE` and helper macros for verbosity/defaults/manual enable-disable. Depends on shell variables named from feature names. Integration role: standardizes configure feature switches and corresponding C preprocessor defines. Risks/study notes: default-enabled/default-disabled helpers rely on `FEATURE` m4 context and are easy to misuse; `AC_DEFINE([$3])` has no explicit value argument, relying on default `1`.
