# Research: sources/mold/third-party/tbb/test/tbb/test_join_node_msg_key_matching.cpp

Source group: `group-007419-27caecac09bb`
Grouped report: `Docs/researches/groups/group-007419-27caecac09bb_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_join_node_msg_key_matching.cpp`
- Purpose: tests preview-style message-based key matching, where message objects expose keys directly rather than requiring constructor functors.
- Important symbols/configuration: enables `TBB_PREVIEW_FLOW_GRAPH_FEATURES`; defines `message_key` for deduction-guide checks; test cases instantiate `generate_test` with `message_based_key_matching<...>` and wrapper types lacking normal `my_key` support.
- Dependencies: `test_join_node.h`, especially the custom `message_based_key_matching` marker and `key_from_message` support.
- Integration role: validates the preview pathway layered on top of the same join-node harness, especially for message types whose usable key source differs from normal field-based extraction.
- Risks: preview feature status means semantics may move; test types intentionally include “broken” traditional key layouts, so failures may be subtle if fallback resolution changes.
- Study notes: this file is the clearest consumer of the `message_based_key_matching` shim declared in the shared header.
