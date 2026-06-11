# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/slices/tests_stack.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/slices/tests_stack.py`
Purpose: tests the `slices.stack` module, which derives stable stack identities from nested slice structure. Important symbols are `slice_with_stack_id`, `stack_id`, `parent_stack_id`, and table functions `ancestor_slice_by_stack(...)` / `descendant_slice_by_stack(...)`; the tests assert same-stack hashing, distinct-stack hashing, parent linkage, root behavior, category sensitivity, and repeated identical-stack queries. Dependencies are only inline `TextProto` traces and the diff-test harness. Integration role is to validate stack-based deduplication and lookup APIs that abstract over individual slice instances. Risks/study notes: returned `stack_id` values are treated as deterministic enough for golden testing, so hash algorithm changes would break tests; ancestor/descendant-by-stack intentionally return all matching instances across repeated identical stacks.
