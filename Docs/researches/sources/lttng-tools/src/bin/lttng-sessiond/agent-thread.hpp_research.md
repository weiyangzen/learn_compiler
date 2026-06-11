# Research: sources/lttng-tools/src/bin/lttng-sessiond/agent-thread.hpp

Source group: `group-007316-930a3a60eae5`
Grouped report: `Docs/researches/groups/group-007316-930a3a60eae5_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/agent-thread.hpp`
- Purpose: declares the agent management thread API with build-time stubs when UST support is absent.
- Important symbols: real declarations under `HAVE_LIBLTTNG_UST_CTL`; inline fallbacks return `true` for launch and `false` for tracing enabled when unsupported.
- Dependencies: only `<stdbool.h>` plus the feature macro.
- Integration role: lets the rest of sessiond compile regardless of UST support while preserving a uniform call surface.
- Risks and study notes: the stub `launch_agent_management_thread()` returning success means “no-op but okay”; code that needs actual agent capability must check `agent_tracing_is_enabled()`.
