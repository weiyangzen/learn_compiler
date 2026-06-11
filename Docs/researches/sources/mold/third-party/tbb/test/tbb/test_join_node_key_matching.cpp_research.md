# Research: sources/mold/third-party/tbb/test/tbb/test_join_node_key_matching.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_join_node_key_matching.cpp`
- Purpose: specializes the generic join-node harness for public `key_matching` policy and adds deduction-guide and concept-constraint coverage.
- Important symbols/configuration: `test_deduction_guides`; `generate_test<serial_test/...>` and `generate_test<parallel_test/...>` instantiated with `MyKey*` message types and `key_matching<int/std::string/&>`; C++20 concepts build argument-validity matrices for constructor bodies.
- Dependencies: `test_join_node.h` and `common/concepts_common.h`.
- Integration role: ensures key-based tuple matching works across user-defined key carriers and reference-key policies, while also pinning template constraints.
- Risks: reference-key cases and custom key wrappers are intentionally tricky; the concept metaprogramming is extensive and can fail noisily under compiler/library changes.
- Study notes: compare this file with the message-key variant to see the difference between external key functors and message-provided `key()` extraction.
