# Research: sources/pkg-config/glib/glib/gsequence.c

Source group: `group-007621-48a89cf4373d`
Grouped report: `Docs/researches/groups/group-007621-48a89cf4373d_research.md`

## `sources/pkg-config/glib/glib/gsequence.c`
- Purpose: implements `GSequence`, a list-like container backed by a balanced binary tree/treap, with stable iterators and efficient sorted insert/search/reordering.
- Core data structures: `_GSequence` stores `end_node`, `data_destroy_notify`, `access_prohibited`, and `real_sequence`; `_GSequenceNode` stores subtree size `n_nodes`, tree links, and payload `data`. The end sentinel’s `data` points back to the owning sequence.
- Important public entry points: creation/destruction (`g_sequence_new`, `g_sequence_free`), traversal (`g_sequence_foreach[_range]`), positional access (`g_sequence_get_begin_iter`, `g_sequence_get_iter_at_pos`, `g_sequence_iter_move`), mutation (`append`, `prepend`, `insert_before`, `remove`, `move`, `move_range`, `swap`), and sorted operations (`sort`, `insert_sorted`, `search`, `lookup`, plus `_iter` variants).
- Internal mechanics: tree order is maintained with node rotations plus a pseudo-random heap priority derived from node addresses (`get_priority`), making this a treap. `n_nodes` supports rank/select operations via `node_get_pos` and `node_get_by_pos`.
- Integration role: this is the concrete implementation behind the API declared in `gsequence.h`. It depends on GLib allocation and diagnostics (`g_new`, `g_free`, `g_slice_new0`, `g_return_*`, `g_warning`, `g_assert`).
- Notable design detail: temporary sequences are created during sort/search/insert-sorted operations so iterator-based user comparators can safely call `g_sequence_iter_get_sequence()` and still see the “real” sequence via `real_sequence`.
- Safety/behavior guardrails: `access_prohibited` blocks re-entrant access during sort/search/foreach-sensitive regions; `check_seq_access()` warns instead of aborting. Iterator invalidation is narrowly scoped to removed elements.
- Risks: correctness depends on subtle sentinel handling (`is_end`, `node_find[_closest]` never exposing end node to user comparators), exact subtree count maintenance after rotations/cuts/joins, and address-derived priority assumptions. Comparator callbacks that mutate the same sequence are explicitly unsupported and can trigger warnings or undefined behavior.
- Study notes: trace `g_sequence_sort_iter()` and `g_sequence_move_range()` to understand the temporary-sequence pattern and the cut/join treap surgery. `node_find_closest()` is the key to “insertion point” semantics.
