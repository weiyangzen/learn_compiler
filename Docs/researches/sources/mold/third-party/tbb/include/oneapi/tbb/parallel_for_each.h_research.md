# Research: sources/mold/third-party/tbb/include/oneapi/tbb/parallel_for_each.h

Source group: `group-007403-78fc811e4af0`
Grouped report: `Docs/researches/groups/group-007403-78fc811e4af0_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/parallel_for_each.h`

Purpose: parallel for-each over iterators/ranges, optionally with dynamic work generation via a `feeder`.

Important symbols/configuration:
- Public `feeder<Item>` abstract interface lets the body `add()` more work items during execution.
- C++20 concept `parallel_for_each_body` accepts bodies invocable either as `body(item)` or `body(item, feeder)`.
- Internal dispatch:
  - `parallel_for_each_operator_selector` chooses body form.
  - `feeder_impl` spawns newly added work as `feeder_item_task`.
  - `for_each_root_task` has iterator-category specializations for input, forward, and random-access iterators.
- `parallel_for_each` overloads support iterator pairs, mutable ranges, const ranges, and optional `task_group_context`.

Dependencies/integration:
- Reuses `parallel_for` for random-access iterators.
- Uses task primitives, aligned storage, small-object allocation, and wait contexts for dynamic work accounting.
- Iterator-category dispatch uses either concepts or classic tag inheritance depending on C++20 availability.

Risks:
- Dynamic work generation means completion depends on correct wait-context reservation/release; the implementation explicitly reserves/releases around spawned feeder tasks.
- Input-iterator handling copies/moves items into an internal block buffer; body semantics differ from forward/random-access cases because original iterators cannot be revisited safely.
- Body signature deduction around feeder support is template-heavy and could be brittle for unusual call operators or generic lambdas.

Study notes:
- The root algorithm is chunked in blocks of 4 for input/forward iterators, but random-access dispatch bypasses that and delegates to `parallel_for`.
- `get_item_type` tries to infer feeder item type from the body’s `operator()`; otherwise it falls back to the iterator value type.
- This header mixes API and substantial scheduling machinery; it is not just overload forwarding.
