# Research: sources/systemtap/stapregex-parse.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-parse.h`
- Declares parser-facing types: `cursor`, `regex_parser`, `print_escaped`, and character-class helpers.
- `cursor` abstracts raw/escaped character iteration and position tracking; `regex_parser` encapsulates parse state plus tag-generation bookkeeping.
- Public entrypoint is `regexp *parse(bool do_tag = true)`.
- Integration role: consumed by both AST construction (`stapregex-tree.cxx`) and top-level DFA generation (`stapregex.cxx`).
- Study note: the header makes the parser’s two main modes explicit: normal parsing and tagged parsing for submatch extraction.
