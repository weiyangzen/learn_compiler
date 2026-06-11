# Research: sources/lttng-tools/m4/ax_check_link_flag.m4

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/m4/ax_check_link_flag.m4`
Purpose: link-time analogue of `AX_CHECK_COMPILE_FLAG`. Symbols/config: `AX_CHECK_LINK_FLAG`, cache `ax_cv_check_ldflags_*`, temporary `LDFLAGS` augmentation. Depends on `AC_LINK_IFELSE` and current language. Integration role: gates linker flags like `-Wl,...` or platform-specific link options. Risks/study notes: compile/link success does not guarantee runtime correctness; cache key again embeds raw flag text.
