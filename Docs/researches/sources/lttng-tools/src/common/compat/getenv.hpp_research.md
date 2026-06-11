# Research: sources/lttng-tools/src/common/compat/getenv.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/getenv.hpp`
- Purpose: secure environment-variable access wrapper that refuses reads in setuid/setgid contexts.
- Important symbols: `lttng_is_setuid_setgid()`, `lttng_secure_getenv()`, `WARN(...)`.
- Dependencies/integration: used by codepaths that consult environment variables but must avoid privilege-escalation pitfalls.
- Risks/study notes: returns `nullptr` with warning instead of exposing environment; simple but security-relevant.
