# Research: sources/lttng-tools/src/bin/lttng-sessiond/kernel.hpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/kernel.hpp`
- Purpose: public declaration surface for kernel-domain helpers implemented in `kernel.cpp`.
- Important symbols: `make_kernel_abi_channel()`, `modules::make_kernel_abi_event_from_event_rule()`, feature probes, tracer lifecycle APIs, syscall mask/query APIs, event notifier registration APIs, and notification-fd registration helpers.
- Dependencies/configuration: includes channel/session/snapshot/kernel trace headers and forward-declares `lttng_event_rule`.
- Integration role: consumed by `main.cpp` and other sessiond components needing kernel tracer setup or kernel ABI conversion.
- Risks/study notes: comments document locking expectations and legacy transitional semantics, especially the unique channel key allocator and event-rule-to-ABI conversion throwing on bad inputs.
