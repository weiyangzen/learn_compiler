# Research: sources/lttng-tools/tests/utils/lttngtest/lttngctl.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/lttngtest/lttngctl.py`
Purpose: abstract control model for LTTng test code: domains, event rules, sessions, channels, trackers, output locations, and controller APIs.

Important symbols/configuration: enums for `TracingDomain`, buffering policies, preallocation, loss mode, regeneration target, and trace format; context types like `VpidContextType` and `JavaApplicationContextType`; event rule hierarchy for UST/kernel/syscall/kprobe/function and agent log-level-aware rules; `Session`, `Channel`, `ProcessAttributeTracker`, and `Controller` ABCs define the contract the CLI wrapper must satisfy.

Dependencies/integration: used by `lttng.py` as the authoritative type system. Random name generation helpers are shared by session/channel defaults.

Risks: some ABCs/documentation describe features not fully implemented by the CLI backend, so interface completeness exceeds implementation completeness; `KernelTracepointEventRule.__init__` forwarding `**locals()` works only because parent parameter names match and may be brittle to refactors.

Study notes: equality semantics on tracepoint rules are implemented carefully to let tests compare configured rules round-trip through MI. Agent domains are explicitly marked via `TracingDomain.is_agent`.
