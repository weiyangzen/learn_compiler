# Research: sources/lttng-ust/include/lttng/urcu/static/pointer.h

Source group: `group-007368-f3ffcbd44aa6`
Grouped report: `Docs/researches/groups/group-007368-f3ffcbd44aa6_research.md`

## `sources/lttng-ust/include/lttng/urcu/static/pointer.h`
Purpose: inline implementations of the RCU pointer primitives for code that is recompiled with the library. Key symbols are `_lttng_ust_rcu_dereference`, `_lttng_ust_rcu_cmpxchg_pointer`, `_lttng_ust_rcu_xchg_pointer`, `_lttng_ust_rcu_set_pointer`, and `_lttng_ust_rcu_assign_pointer`, all built on URCU barriers and `uatomic_*`. Integration role is the low-level implementation backing the inline path from `pointer.h`; risk is that memory-ordering semantics are embedded directly in macros and must stay correct.
