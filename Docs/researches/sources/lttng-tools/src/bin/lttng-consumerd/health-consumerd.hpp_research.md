# Research: sources/lttng-tools/src/bin/lttng-consumerd/health-consumerd.hpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-consumerd/health-consumerd.hpp`
Purpose: declares consumerd-specific health types and the health thread API. Symbols/config: `enum health_type_consumerd`, `health_consumerd`, `thread_manage_health_consumerd`, `health_quit_pipe`. Depends on `<lttng/health-internal.hpp>`. Integration role: shared contract between the main daemon and health thread implementation. Risks/study notes: enum order implicitly maps to bits in health replies.
