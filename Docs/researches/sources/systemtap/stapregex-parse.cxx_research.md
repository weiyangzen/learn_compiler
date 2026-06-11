# Research: sources/systemtap/stapregex-parse.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-parse.cxx`
- Recursive-descent parser from regex source text into the internal AST (`regexp` subclasses).
- `cursor` provides escaped-character aware traversal while preserving original positions for diagnostics; it reimplements C-like escapes because SystemTap string literals keep backslashes intact.
- `regex_parser::parse()` optionally inserts tag ops for subexpression capture, starting with group 0 around the whole expression when tagged mode is enabled.
- Parsing supports alternation, concatenation, closures (`* + ? {m,n}`), grouping including non-capturing `(?:...)`, anchors `^`/`$`, character classes, named POSIX-like classes, and escape sequences.
- Safety bounds: repetition counts are capped by `MAX_DFA_REPETITIONS` (`12345`), and many malformed constructs produce `regex_error` with source positions.
- Integration role: front-end for the regex compiler used by `stapregex.cxx`.
- Risks/study notes: uses GNU `case '4' ... '7'` syntax; some recovery is intentionally minimal; character-class inversion excludes `'\0'`, matching later engine assumptions.
