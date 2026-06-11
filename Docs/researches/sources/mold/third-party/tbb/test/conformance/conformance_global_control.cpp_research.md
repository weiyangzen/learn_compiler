# Research: sources/mold/third-party/tbb/test/conformance/conformance_global_control.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_global_control.cpp`
- Purpose: conformance/regression tests for `oneapi::tbb::global_control` and related scheduler lifetime APIs, including stack size, max parallelism, nested/overlapping controls, auto-init behavior, `terminate_on_exception`, and `task_scheduler_handle` lifetime/finalization.
- Important symbols/config: `MB` constant, `RunWorkersLimited`, `TestWorkersConstraints`, `TestAutoInit`, `TestMultipleControls`, and long-jump based terminate testing; several cases are platform/feature gated, including Windows UI exclusions and exception/static-runtime constraints.
- Dependencies/integration: relies on concurrency/CPU-time helpers (`ExactConcurrencyLevel`, `TestCPUUserTime`, `SpinBarrier`, `DummyBody`) plus `parallel_for`; this file validates scheduler-wide control semantics rather than container/node-local behavior.
- Risks/study notes: tests use sleeps and concurrency heuristics to let worker pools quiesce, so they are timing-sensitive by construction; the terminate-on-exception test intentionally uses `setjmp`/`longjmp`, which is noted as destructor-unsafe and therefore brittle.
