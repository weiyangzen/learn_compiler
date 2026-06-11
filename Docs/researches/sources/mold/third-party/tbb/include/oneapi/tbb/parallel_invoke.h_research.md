# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_invoke.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_invoke.h`

Purpose: run multiple callables in parallel, optionally under a caller-supplied `task_group_context`.

Important symbols/configuration:
- `function_invoker<Function, WaitObject>`: task wrapper that executes one callable and releases a wait object.
- `invoke_subroot_task<F1,F2,F3>`: helper task for batching three functions under one subroot with reference-counted completion.
- `invoke_recursive_separation(...)`: recursive variadic decomposition into spawned tasks and/or subroots.
- Public API: `parallel_invoke(Fs&&... fs)` with at least two callables; last argument may instead be a `task_group_context`.

Dependencies/integration:
- Uses low-level task APIs, `wait_context`, `small_object_allocator`, and `task_group_context`.
- `invoke_helper` peels the variadic pack to detect whether the last argument is a context or just another callable.

Risks:
- Variadic parsing is template-based rather than tagged; misuse depends on overload resolution with the last argument.
- Subroot lifetime is manual via `ref_count`; correctness depends on every path calling `release`.
- No explicit ordering or affinity guarantees; this is purely parallel fan-out/fan-in.

Study notes:
- Implementation prefers a trinary decomposition: a subroot handles three functions, then recursion continues on the remainder.
- The single- and two-/three-function paths avoid heap subroots and use simpler spawning patterns.
- This header is mostly algorithm machinery; no hidden runtime calls beyond generic tasking.
