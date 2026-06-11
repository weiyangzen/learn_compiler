# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_body_impl.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_body_impl.h`
- Purpose: internal type-erased body wrappers and helper task classes for flow graph nodes.
- Important symbols: `Policy<>` and `has_policy<>` meta-helpers; `graph_policy_namespace` policy tags including `rejecting`, `reserving`, `queueing`, `lightweight`, and `key_matching`. Body abstractions: `input_body`, `function_body`, `multifunction_body`, `type_to_key_function_body` plus `*_leaf` implementations that store concrete functors. Task wrappers: `forward_task_bypass`, `apply_body_task_bypass`, `input_node_task_bypass`. `threshold_regulator` adapts decrement messages for limiter-like nodes.
- Behavior: wrappers clone and invoke arbitrary user bodies through virtual interfaces. Several specializations handle `continue_msg` efficiently. Task bypass classes call node methods and normalize `SUCCESSFULLY_ENQUEUED` to `nullptr`.
- Configuration: directly depends on `__TBB_PREVIEW_FLOW_GRAPH_TRY_PUT_AND_WAIT` and `__TBB_requires` concept-style constraints. The header must only be included through `flow_graph.h`.
- Dependencies: assumes surrounding `tbb::detail::d2` context from `flow_graph.h`; also relies on graph/task/message types not defined here.
- Integration role: key runtime plumbing between user-provided node bodies and internal graph scheduling/task execution.
- Risks: heavy template/virtual layering means subtle ABI and ownership interactions. Many referenced types are external to this snippet, so full behavior needs surrounding flow graph definitions.
- Study notes: separate this into two concerns: body type erasure and task scheduling adapters. The policy tags are compile-time configuration for graph node templates.
