# Research: sources/lttng-ust/include/lttng/urcu/pointer.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/urcu/pointer.h`
Purpose: public RCU pointer-operation API. It either exposes inline/static implementations via `lttng/urcu/static/pointer.h` or declares symbol-backed wrappers like `lttng_ust_rcu_dereference_sym`, `lttng_ust_rcu_cmpxchg_pointer_sym`, and `lttng_ust_rcu_set_pointer_sym`, while preserving source types through statement expressions. Integration role is common pointer publication/dereference support for tracing and URCU users; risk is the deprecated ABI quirk where `set_pointer_sym` still returns a value even though the macro API is `void`.
