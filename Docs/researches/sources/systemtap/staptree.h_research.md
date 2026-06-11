# Research: sources/systemtap/staptree.h

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staptree.h`
- Purpose: declaration of the full SystemTap parse/elaboration tree and visitor framework.
- Important symbols: `semantic_error`; `exp_type`/`exp_type_details`; expression hierarchy (`literal_*`, `binary_expression`, `target_symbol`, `cast_op`, `autocast_op`, `functioncall`, `print_format`, `stat_op`, `hist_op`); declaration hierarchy (`vardecl`, `functiondecl`); statement hierarchy (`block`, `if_statement`, `foreach_loop`, `embeddedcode`, `return_statement`); probe structures (`probe_point`, `probe`, `probe_alias`); visitors (`visitor`, `traversing_visitor`, `varuse_collecting_visitor`, `update_visitor`, `deep_copy_visitor`).
- Dependencies/configuration: `staputil.h`, `stringtable.h`, `privilege.h`; forward declarations for parser/session types; localization-aware error macros such as `SEMANTIC_ERROR` and `PARSE_ERROR`.
- Integration role: central ABI for front-end and middle-end passes. Any parser, elaborator, optimizer, or code generator that manipulates SystemTap syntax depends on these node layouts and visitor contracts.
- Design details: raw pointers are used pervasively for AST ownership; `indexable` is a tagged union abstraction over `symbol` and `hist_op`; `target_symbol::component` models struct members, array indexes, and pretty-print markers; `print_format` contains a parsed format-component model instead of keeping only raw text.
- Risks: ownership is mostly manual and non-obvious, especially for raw AST pointers and `semantic_error::chain`; `deep_copy_visitor` intentionally does not copy symbol referents, so callers must understand re-resolution requirements; visitor APIs are large and any new AST type must be threaded through many interfaces.
- Study notes: use this header as the map for the AST vocabulary, then read `staptree.cxx` for behavior. The comments around pretty-printing, side-effect analysis, and lock-pushdown constraints explain why several node classes expose extra semantic hooks.
