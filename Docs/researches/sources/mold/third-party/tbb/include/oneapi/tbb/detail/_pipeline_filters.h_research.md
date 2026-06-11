# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_pipeline_filters.h

Source group: `group-007402-b59e3bed9d39`
Grouped report: `Docs/researches/groups/group-007402-b59e3bed9d39_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_pipeline_filters.h`
- Purpose: core internal machinery for `parallel_pipeline` filters, token transport, parse-tree filter composition, and runtime-owned filter creation.
- Important symbols: `base_filter`, `flow_control`, `token_helper`, `use_allocator`, `concrete_filter` specializations for input/intermediate/output stages, `filter_node`, `filter_node_ptr`, `filter_node_leaf`, `filter_input`, `filter_output`.
- Dependencies/integration: ties together `_task.h`, `_pipeline_filters_deduction.h`, `_utils.h::invoke`, `tbb_allocator`-style runtime allocation, and exported runtime types/functions in `r1` like `pipeline`, `stage_task`, `allocate_memory`, `deallocate_memory`, `set_end_of_input`.
- Configuration: filter mode bits encode serial/order/nullability; fallback trivial-copyability emulation exists for older compilers.
- ABI/implementation notes: tokens may be passed either as raw `void*` reinterpretations for small trivially copyable types or heap-allocated objects for larger/non-trivial ones. `filter_node` uses intrusive atomic refcounting and explicit runtime deallocation.
- Risks: the `void*` token encoding is subtle and depends on object size/trivial copyability assumptions. Ownership of heap-backed tokens and cancellation cleanup flows through `finalize`, so leaks or double-destroys would arise if stage integration is wrong.
