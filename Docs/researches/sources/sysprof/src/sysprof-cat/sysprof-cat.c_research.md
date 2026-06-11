# Research: sources/sysprof/src/sysprof-cat/sysprof-cat.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-cat/sysprof-cat.c`
- Purpose: loads a Sysprof capture document and dumps a textual representation of document metadata, callgraph, marks, and counters.
- Important symbols/config:
  - Options: `--no-callgraph`, `--no-counters`, `--no-marks`, `--no-metadata`.
  - Uses `DexPromise`/`DexFuture` helpers to await async document loading and async callgraph construction inside `sysprof_cat_fiber()`.
  - `augment_cb()` populates per-node `Augment {size,total}` counts for callgraph printing.
- Dependencies: `libdex`, `sysprof.h`, private callgraph/symbol internals, GLib main loop and markup escaping.
- Integration role: inspection/debugging tool for `.syscap` contents without the GUI.
- Risks:
  - `dump_metadata()` checks `if (metadatas == 0)` instead of `n_metadatas == 0`, so the empty-metadata fast path is wrong.
  - `dump_counters()` prints `offset:` using `sysprof_document_counter_value_get_time()` again; likely intended a different accessor.
  - Printed symbol names in callgraph are not markup-escaped.
- Study notes: output is custom structured text, not JSON; all heavy operations are still async even though the tool presents synchronously.
