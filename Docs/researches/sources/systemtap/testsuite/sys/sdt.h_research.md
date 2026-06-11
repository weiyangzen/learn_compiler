# Research: sources/systemtap/testsuite/sys/sdt.h

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/sys/sdt.h`
- Testsuite wrapper for SDT probe macros, either providing an embedded compatibility implementation or delegating to the system header via `#include_next`.
- Important symbols: SDT metadata constants (`UPROBE1_TYPE`, `UPROBE2_TYPE`, `KPROBE2_TYPE`), assembly emitters (`STAP_PROBE_DATA_`, `STAP_PROBE_POINT`), arity macros `STAP_PROBE` through `STAP_PROBE10`, and DTrace aliases.
- Integration role: ABI/tooling-critical fixture for tests that need deterministic `.probes` section layout or older compatibility behavior.
- Risks/study notes: inline assembly is architecture-, compiler-, and ABI-sensitive; several conditionals exist for 32/64-bit, endianness, semaphores, and GCC version quirks.
