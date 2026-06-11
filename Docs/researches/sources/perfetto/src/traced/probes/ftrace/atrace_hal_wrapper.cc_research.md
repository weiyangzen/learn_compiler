# Research: sources/perfetto/src/traced/probes/ftrace/atrace_hal_wrapper.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/ftrace/atrace_hal_wrapper.cc`
Wraps dynamically loaded Android atrace HAL entry points (`ListCategories`, `EnableCategories`, `DisableAllCategories`, `ForgetService`) behind a small RAII class. On Android it allocates a `DynamicLibLoader`; elsewhere methods degrade to empty-success behavior, which avoids breaking non-Android builds while making the wrapper effectively inert. Risk is silent feature absence when symbols are unavailable: category listing becomes empty and enable/disable calls return failure or success depending on method.
