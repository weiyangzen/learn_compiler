# Research: sources/systemtap/stapregex-tree.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-tree.cxx`
- Implements regex AST node behaviors, range algebra, NFA instruction emission, and some construction-time optimizations.
- `range` supports segment-based character sets, `range_union`, and `range_invert`; `range_invert` deliberately excludes `'\0'` from the normal inverted domain start.
- `ins_optimize()` collapses chained `GOTO`s and simplifies some `FORK` patterns in the NFA.
- Each AST node (`null_op`, `anchor_op`, `tag_op`, `match_op`, `alt_op`, `cat_op`, `close_op`, `closev_op`, `rule_op`) computes instruction size and emits into contiguous `ins` storage.
- Helper constructors like `str_to_re`, `make_alt`, and `make_dot` perform small structural optimizations, especially for merging character-class alternatives.
- Integration role: middle layer between parsing and DFA conversion.
- Risks/study notes: ownership is manual and asymmetric; `regexp` destructors do not recursively free children, so callers must understand retention/lifetime conventions.
