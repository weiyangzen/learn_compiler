# Research: sources/systemtap/stapregex.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex.cxx`
- Top-level adapter from regex strings to reusable compiled `stapdfa` objects tied to a `systemtap_session`.
- `regex_to_stapdfa()` memoizes DFAs in `s->dfas`, assigns unique function names, and updates session-wide maxima for tag/map storage sizing.
- `stapdfa` constructor parses the regex and compiles it to a DFA with snippets `goto match_success;` / `goto match_fail;`, translating `regex_error` into `SEMANTIC_ERROR`.
- `emit_declaration()` generates a C matcher function operating on `struct context`, using `c->last_match` storage for matched string, result flag, and tag data.
- `emit_matchop_start/end()` provide convenient wrappers for embedding generated calls into larger translated expressions.
- Integration role: this is the boundary from compiler internals to emitted SystemTap runtime code.
- Risks/study notes: generated code assumes specific context fields/macros exist; `strlcpy` truncation behavior is inherited; regex compilation failures are surfaced as semantic compile errors, not runtime issues.
