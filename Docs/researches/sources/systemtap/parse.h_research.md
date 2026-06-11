# Research: sources/systemtap/parse.h

Source group: `group-007654-c3f243f87417`
Grouped report: `Docs/researches/groups/group-007654-c3f243f87417_research.md`

## `sources/systemtap/parse.h`
- Purpose: public parser interface and token/location data model shared with the rest of SystemTap.
- Important symbols: `source_loc`, `token`, `token_type`, `token_junk_type`, `parse_context`, `macrodecl`, `parser_completion_state`, `parse_flag`, and exported entry points `parse()`, `parse_library_macros()`, `parse_synthetic_probe()`, `parse_all()`.
- Dependencies: includes `staptree.h` for AST types such as `probe_point` and `stringtable.h` for `interned_string`; forward-declares `systemtap_session`, `stapfile`, and `probe`.
- Integration role: defines the ABI between lexer/parser implementation and callers, especially error-reporting metadata (`token::adjust_location`, `junk_message`) and language-server completion state.
- Risks: `token` copies preserve raw `chain` pointers, so lifetime is external; `parser_completion_state` stores raw AST/token pointers that outlive parser execution only if upstream ownership remains valid.
- Study notes: `privilege.h` comments about stable bit encodings have an analogue here in parser-facing enums and flags; downstream code likely treats these enums as protocol-like state.
