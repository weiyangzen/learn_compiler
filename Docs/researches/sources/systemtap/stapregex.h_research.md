# Research: sources/systemtap/stapregex.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex.h`
- Public wrapper interface for compiled SystemTap DFAs.
- `stapdfa` stores function name, original input, source token, AST/DFA internals, and tag-mode flag; exposes counts for states/map items/tags and code-emission helpers.
- Declares `regex_to_stapdfa()` as the session-level cache/lookup API.
- Integration role: lightweight façade shielding most callers from `stapregex::*` implementation types.
- Study note: most of the useful behavior is in emission and metrics; ownership of AST/DFA internals is entirely inside `stapdfa`.
