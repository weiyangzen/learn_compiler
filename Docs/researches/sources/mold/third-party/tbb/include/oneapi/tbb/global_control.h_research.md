# Research: sources/mold/third-party/tbb/include/oneapi/tbb/global_control.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/global_control.h`

Purpose: public controls for process-wide scheduler settings and task-scheduler attachment/finalization.

Important symbols/configuration:
- `global_control::parameter` enum: `max_allowed_parallelism`, `thread_stack_size`, `terminate_on_exception`, internal `scheduler_handle`.
- `global_control(parameter, size_t)` creates an active control object; destructor destroys it via exported runtime calls.
- `active_value(parameter)` queries effective runtime value.
- `task_scheduler_handle`: RAII wrapper for attached scheduler lifetime, move-only, default-empty, attachable via `task_scheduler_handle(attach)`.
- Finalization constants: `release_nothrowing`, `finalize_nothrowing`, `finalize_throwing`.
- Free functions `finalize(task_scheduler_handle&)` and `finalize(..., std::nothrow_t)` expose blocking worker termination.

Dependencies/integration:
- Runtime entry points live in `detail::r1`: `create`, `destroy`, `global_control_active_value`, `get`, `finalize`.
- Uses `_attach.h`, `_exception.h`, `_template_helpers.h` for attach tag and exception wrapper support.
- Re-exports `global_control`, `attach`, `finalize`, `task_scheduler_handle`, and `unsafe_wait` into `tbb::v1`.

Risks:
- Parameter semantics are runtime-defined; this header only validates obvious bad values (`max_allowed_parallelism != 0`, Windows-specific stack-size constraints).
- `task_scheduler_handle::release()` finalizes with nonthrowing release semantics and nulls the handle; callers relying on blocking termination must use `finalize`.
- `unsafe_wait` is surfaced from `r1`, hinting that some low-level waiting API is intentionally exposed but not defined here.

Study notes:
- This is an ABI-sensitive wrapper header: `global_control` keeps `my_reserved` specifically for backward compatibility.
- Behavior is largely in exported runtime functions, so source study here is about API/lifetime rules rather than scheduling internals.
