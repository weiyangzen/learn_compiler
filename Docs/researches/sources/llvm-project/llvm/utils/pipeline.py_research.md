# Research: sources/llvm-project/llvm/utils/pipeline.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/pipeline.py`
- Purpose: parses, serializes, counts, splits, removes, copies, and prunes LLVM new-pass-manager pipeline strings represented as nested list objects.
- Important symbols/config: `fromStr`, `toStr`, `count`, `split`, `remove`, `copy`, `prune`; pipeline nodes are `[manager_kind_or_None, payload]`.
- Dependencies: pure Python only; self-tests via `unittest` in `__main__`.
- Integration role: utility library used by `reduce_pipeline.py`.
- Risks: parser is minimal and assumes simple comma/parenthesis grammar with no escaping or whitespace handling. Internal representation is ad hoc and not type-safe.
- Study notes: `prune` removes empty pass-manager nodes after structural edits; the embedded tests document intended semantics well.
