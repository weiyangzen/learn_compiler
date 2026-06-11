# Research: sources/mold/third-party/tbb/test/conformance/conformance_function_node.cpp

Source group: `group-007415-132c0bac2a82`
Grouped report: `Docs/researches/groups/group-007415-132c0bac2a82_research.md`

## `sources/mold/third-party/tbb/test/conformance/conformance_function_node.cpp`
- Purpose: conformance tests for `function_node`, covering constructors, inheritance, rejecting/queueing buffering behavior, copy-body/copy-constructor semantics, broadcast, priorities, concurrency limits, input/output type requirements, CTAD, and `std::invoke` support.
- Important symbols/config: uses `input_msg`/`output_msg` custom message types; `test_deduction_guides_common` enumerates constructor deduction cases; `test_fn_invoke` verifies pointer-to-member function/object bodies when `__TBB_CPP17_INVOKE_PRESENT` is available.
- Dependencies/integration: built on `conformance_flowgraph.h` plus `common/test_invoke.h`; this file is the `function_node` specialization of the generic graph-node harness and complements shared graph reset tests elsewhere.
- Risks/study notes: buffering expectations differ for rejecting vs queueing policies and are delegated through shared helpers; because the body and copy tests use synthetic copy-counting objects, failures often indicate node-body storage/copy semantics rather than functional execution logic.
