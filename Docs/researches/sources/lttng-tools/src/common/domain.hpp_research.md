# Research: sources/lttng-tools/src/common/domain.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/domain.hpp`
- Purpose: declares `lttng::domain_class`, agent-domain classification helper, and `fmt` formatting for the C++ enum.
- Important symbols: `enum class domain_class`, `is_agent_domain()`, `formatter<lttng::domain_class>`.
- Dependencies/integration/risks: used as the higher-level typed domain abstraction above C enums; `is_agent_domain()` hardcodes which classes are agent-backed, so adding a new agent domain needs updates here and in conversion code.
