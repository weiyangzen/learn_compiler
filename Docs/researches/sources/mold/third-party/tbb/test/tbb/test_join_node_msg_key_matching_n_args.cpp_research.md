# Research: sources/mold/third-party/tbb/test/tbb/test_join_node_msg_key_matching_n_args.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_join_node_msg_key_matching_n_args.cpp`
- Purpose: scales message-based key matching tests across many tuple arities.
- Important symbols/configuration: preview feature enabled; tuple aliases `T1`..`T10` composed from `MyMessageKey*` wrappers; workload macro trims cases in low-workload debug builds.
- Dependencies: `test_join_node.h` and its message-key-matching support.
- Integration role: breadth test for variadic preview key matching, analogous to the non-preview n-args file.
- Risks: same compile-time/object-size pressure as other n-arg join tests, plus preview-feature churn.
- Study notes: semantically redundant with the smaller message-key file, but important for arity stress.
