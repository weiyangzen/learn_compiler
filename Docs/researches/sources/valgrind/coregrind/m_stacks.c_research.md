# Research: sources/valgrind/coregrind/m_stacks.c

## Purpose

`m_stacks.c` tracks client stack ranges and reports stack pointer movement to tools. It maintains registered stacks, answers stack limit queries for stack unwinding and diagnostics, detects likely stack switches, and emits memory-state transitions when a stack grows or shrinks.

The file models the main stack and any client-registered alternate stacks. It does not itself perform virtual memory growth; stack expansion is handled elsewhere, with this module updating the registered stack range when notified.

## Important APIs and Data Structures

- `Stack`: linked-list node with a Valgrind stack id, inclusive `start` and `end` addresses, next pointer, and optional `outer_id` for inner-Valgrind client requests.
- `stacks`: head of the registered stack list.
- `next_id`: next stack id to allocate. The automatically registered main stack gets id 0.
- `current_stack`: cached stack containing the most recently observed stack pointer.
- Public API:
  - `VG_(register_stack)(Addr start, Addr end)`
  - `VG_(deregister_stack)(UWord id)`
  - `VG_(change_stack)(UWord id, Addr start, Addr end)`
  - `VG_(stack_limits)(Addr SP, Addr *start, Addr *end)`
  - `VG_(unknown_SP_update_w_ECU)(Addr old_SP, Addr new_SP, UInt ecu)`
  - `VG_(unknown_SP_update)(Addr old_SP, Addr new_SP)`

Internal helpers are `find_stack_by_addr`, `move_Stack_one_step_forward`, and `complaints_stack_switch`.

## Control Flow

`VG_(register_stack)` normalizes reversed start/end inputs, allocates a `Stack`, assigns the next id, pushes it onto the list, sets `current_stack` for the first stack, logs the registration, and mirrors the registration to an outer Valgrind when inner client requests are enabled.

`VG_(deregister_stack)` clears `current_stack` if necessary, unlinks the matching stack by id, mirrors deregistration to the outer Valgrind, and frees the node. Missing ids are ignored.

`VG_(change_stack)` finds a registered stack by id and updates its inclusive bounds. This is used by client stack-change requests and by the signal module after extending the main stack.

`find_stack_by_addr` first checks the list head, then scans the linked list. Every 64 searches that find a non-head match, it moves the matched stack one position toward the front to improve future lookup locality.

`VG_(stack_limits)` combines registered-stack metadata with address-space-manager segment metadata. If `SP` belongs to a registered stack, it begins with that stack's range. It then verifies the containing segment is readable/writable or an upper stack reservation segment, clamps the start and end to mapped or reserved segment boundaries, handles the special case where `SP` lies in a stack reservation by inspecting the next anonymous client segment, and returns zero limits if the resulting range is invalid.

`VG_(unknown_SP_update)` and `VG_(unknown_SP_update_w_ECU)` are performance-critical tool-notification entry points used when generated code reports a stack pointer change. Macro-expanded control flow first detects movement to a different registered stack and updates `current_stack` without emitting memory changes. It then suppresses very large deltas as probable stack switches after issuing limited warnings. For ordinary same-stack movement, upward movement calls `VG_TRACK(die_mem_stack, old_SP, delta)`, while downward movement calls either `VG_TRACK(new_mem_stack, new_SP, -delta)` or `VG_TRACK(new_mem_stack_w_ECU, new_SP, -delta, ecu)`.

## Dependencies

This module depends on core basics, debug logging, assertions, printing, malloc/free, address-space manager, options, stack public API, tool interface tracking hooks, and inner-Valgrind client request support when enabled.

Important external APIs include `VG_(am_find_nsegment)`, `VG_(am_next_nsegment)`, `VG_(malloc)`, `VG_(free)`, `VG_(debugLog)`, user-message printing, `VG_(clo_max_stackframe)`, `VG_(clo_verbosity)`, `VG_(clo_xml)`, and `VG_TRACK`.

## Integration Points

- Client requests register, deregister, and change stack ranges through the public stack API.
- `m_signals.c` calls `VG_(change_stack)` when automatic main-stack growth changes the stack base.
- `m_stacktrace.c` calls `VG_(stack_limits)` to bound stack unwinding.
- Dynamic instrumentation emits calls to `VG_(unknown_SP_update)` variants when stack-pointer changes cannot use specialized fast paths.
- Tools consume `new_mem_stack`, `new_mem_stack_w_ECU`, and `die_mem_stack` events to maintain shadow state for stack memory.
- Inner-Valgrind support mirrors stack registrations into the outer Valgrind with `VALGRIND_STACK_*` requests.

## Risks

- Stack ranges are inclusive and caller-provided; incorrect bounds can affect stack switching detection, unwinding limits, and tool memory state.
- `VG_(change_stack)` does not normalize reversed bounds, unlike `VG_(register_stack)`.
- Large stack pointer jumps are classified as stack switches and do not update memory permissions; this is intentional but can hide real very-large stack frame transitions unless `--max-stackframe` is adjusted.
- `current_stack` caching relies on all relevant stacks being registered. Unregistered custom stacks can trigger warnings and suppress stack memory tracking.
- `VG_(stack_limits)` can return zero limits when address-space metadata and registered ranges disagree, limiting stack trace depth.

## Test/Build Signals

Tests should cover stack registration with normal and reversed bounds, deregistration of current and non-current stacks, stack range changes, stack lookup after many registered stacks, stack limit clamping against address-space segments, and unknown SP updates for same-stack growth, same-stack shrink, stack switch, and large delta warning paths.

Build signals include successful compilation with and without `ENABLE_INNER_CLIENT_REQUEST`, plus tool-interface builds that provide `VG_TRACK` events. Runtime signals include user warnings about client stack switches and debug logs under the `stacks` component.
