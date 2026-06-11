# Research: sources/mold/third-party/tbb/test/common/parallel_invoke_common.h

Source group: `group-007413-d148b27f8784`
Grouped report: `Docs/researches/groups/group-007413-d148b27f8784_research.md`

## `sources/mold/third-party/tbb/test/common/parallel_invoke_common.h`
Template metaprogramming support for `parallel_invoke` tests. `generate_tuple*` builds tuples of functors at compile time, `invoke_tree` recursively creates multi-level invoke trees with `DummyBody` work at leaves, and `parallel_invoke_call` dispatches a generated tuple optionally with `task_group_context`. Dependencies are small (`parallel_invoke`, `dummy_body.h`); study note: this file is mostly about scalable functor generation rather than assertions, so it is intended to be used by higher-level tests.
