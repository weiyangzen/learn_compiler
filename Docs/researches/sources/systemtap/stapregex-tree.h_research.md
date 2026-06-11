# Research: sources/systemtap/stapregex-tree.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-tree.h`
- Declares the regex AST, character-range model, NFA instruction format, and related helpers.
- `ins` is the key binary representation: a compact union encoding opcodes `CHAR`, `GOTO`, `FORK`, `ACCEPT`, `TAG`, `INIT`, with inline CHAR tables.
- `regexp` is the polymorphic base class with size calculation, compilation, anchoring hint, and pretty-print support; subclasses model all regex operators.
- Tag numbering is standardized via `TAG_START(n)` / `TAG_END(n)`.
- Integration role: foundational internal ABI for the entire regex compiler stack.
- Study note: comments explain the priority semantics of `FORK`, which matter later in tagged DFA construction.
