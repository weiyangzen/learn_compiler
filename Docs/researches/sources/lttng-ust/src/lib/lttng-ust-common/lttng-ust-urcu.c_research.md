# Research: sources/lttng-ust/src/lib/lttng-ust-common/lttng-ust-urcu.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-common/lttng-ust-urcu.c`
Large userspace-RCU implementation specialized for LTTng-UST: thread registry, grace-period synchronization, membarrier acceleration, fork handling, and reader TLS lifecycle. Key state includes `lttng_ust_urcu_gp`, TLS `lttng_ust_urcu_reader`, registry arena/chunks, `rcu_gp_lock`, `rcu_registry_lock`, and APIs like `lttng_ust_urcu_synchronize_rcu()`, `*_register_thread()`, `*_before_fork()`, `*_after_fork_*()`. Risks/study notes: correctness depends on signal masking plus memory barriers, registry memory is intentionally non-relocatable after publication, destructor/refcount behavior is subtle, and Linux/non-Linux `mremap`/`membarrier` fallbacks materially change performance and failure behavior.
