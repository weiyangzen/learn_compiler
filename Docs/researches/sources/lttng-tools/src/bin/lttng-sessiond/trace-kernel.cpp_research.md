# Research: sources/lttng-tools/src/bin/lttng-sessiond/trace-kernel.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trace-kernel.cpp`
Creates and destroys kernel event-notifier rule objects derived from trigger conditions. Important flow: extract trigger condition/event rule, allocate `ltt_kernel_event_notifier_rule`, retain trigger ref, borrow filter bytecode pointer, and free asynchronously with `call_rcu()` in `trace_kernel_destroy_event_notifier_rule()`. Integration role: kernel-side companion for trigger notification/error-accounting setup. Risks/study notes: `filter` is explicitly non-owned; lifetime depends on the trigger; destructor closes `fd` if present and defers memory reclamation via RCU.
