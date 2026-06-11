# Research: sources/perfetto/src/protozero/filtering/filter_util_test_messages.proto

Source group: `group-007493-653779d4aadb`
Grouped report: `Docs/researches/groups/group-007493-653779d4aadb_research.md`

## `sources/perfetto/src/protozero/filtering/filter_util_test_messages.proto`
- Purpose: test schema corpus for `FilterUtil`, `MessageFilter`, versioning, passthrough, semantic-type, and lookup behaviors.
- Important configuration: imports `proto_filter_options.proto` and uses field annotations for `passthrough`, `filter_string`, `semantic_type`, `allow_v2_with_semantic_type`, and `allow_v1_with_filter_string`.
- Coverage themes: simple schemas, nested recursion, dedupe candidates, field lookup paths, text printing with reachable subsets, passthrough submessages, string-filterable fields, semantic-type validation failures, and message-filter end-to-end fixtures.
- Integration role: source of the generated descriptor blob used in unit tests (`filter_util_test_messages.descriptor.h` referenced elsewhere).
- Risks: comments encode test intent; semantic enum names like `SEMANTIC_TYPE_ATRACE`/`JOB` matter for bytecode/text expectations. `proto2` presence/optional semantics are assumed in tests.
- Study notes: `ValidationRoot` is the negative schema proving non-string `semantic_type` annotation rejection; `PrintRootSubset` is used to test reachability-pruned text rendering.
