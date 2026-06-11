# Research: sources/systemtap/elaborate.h

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/elaborate.h`
Purpose: central semantic/elaboration interface for SystemTap AST processing: symbol resolution (`symresolution_info`), type resolution (`typeresolution_info`), probe derivation (`derived_probe`, `derived_probe_group`, `derived_probe_builder`), alias expansion, probewrite evaluation, and constant folding. Important symbols are the visitor-based passes, `match_node`/`match_key` probe-point matcher tree, and fixpoint helpers `update_visitor_loop` / `var_expand_const_fold_loop`; dependencies are the AST/session types from `staptree.h`, `parse.h`, `session.h`, ELF/DWARF via `libdw`, and privilege handling. Integration role: this header defines the pass pipeline contract used between parsing and translation/unparsing. Risks/study notes: many routines are intentionally non-throwing during ordinary type failures, so error reporting is side-effectful through `session.print_error()`; alias recursion and probe duplication/unprivileged stamping are explicit concerns.
