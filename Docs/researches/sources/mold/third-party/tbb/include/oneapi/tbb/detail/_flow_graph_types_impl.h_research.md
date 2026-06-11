# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_types_impl.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_flow_graph_types_impl.h`
- Purpose: internal flow-graph type support for key-matching joins, tuple metaprogramming, aligned storage, and `tagged_msg` variant-like payloads. It is explicitly gated behind `__TBB_flow_graph_H`.
- Important symbols: `KeyTrait`, `wrap_tuple_elements`, `wrap_key_tuple_elements`, `make_sequence`, `aligned_pair`/`aligned_triple`, `WrapperBase`/`Wrapper<T>`, `tagged_msg<TagType,...>`, helpers `cast_to`, `is_a`, and `op_stat`.
- Dependencies/integration: assumes surrounding flow-graph machinery provides `type_to_key_function_body`, `aligned_space`, `throw_exception`, `exception_id::bad_tagged_msg_cast`, and `punned_cast`. `tagged_msg` is the visible integration point for typed flow-graph messages.
- ABI/implementation notes: manual storage uses `char[]`, placement `new`, explicit destruction, `alignas`, virtual dispatch, and `dynamic_cast`. `tagged_msg` is not a `std::variant`; its behavior depends on RTTI and wrapper layout.
- Risks: heavy manual lifetime management, array-specialized wrapper complexity, and `dynamic_cast` cost. Misuse of unlisted message types intentionally fails via incomplete `ERROR_Type_Not_allowed...`. Exception-safety is handled with unwind guards, but this area is fragile and worth tracing carefully.
