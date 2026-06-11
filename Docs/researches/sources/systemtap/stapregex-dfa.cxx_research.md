# Research: sources/systemtap/stapregex-dfa.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-dfa.cxx`
- Implements tagged NFA-to-DFA compilation plus code emission for the SystemTap regex engine.
- `stapregex_compile()` wraps input regexes with padding/fail rules, compiles to `ins` NFA, optimizes it, and constructs a `dfa` with match/fail snippets.
- Core algorithm pieces are `te_closure()` for tagged epsilon-closure with transition priorities, `find_equivalent()` for state reuse via tag-map reordering, and `compute_action()` / `compute_finalizer()` for emitted tag updates.
- `arc_priority` machinery encodes ordered nondeterministic preferences from `FORK` instructions; overflow is detected and reported as `regex_error`.
- Emission methods generate C code over `YYCURSOR`/`YYTAG`/`YYFINAL` macros, with special handling for accept states, NUL termination, longest-match tagged semantics, and unknown-character default spans.
- Integration role: this is the engine that turns parsed regex AST/NFA structures into executable matcher code used later by `stapregex.cxx`.
- Risks/study notes: code is assert-heavy and assumes invariant preservation; comments note known limits around deep branching and an extra fail-state artifact; ownership of temporary regex scaffolding is delicate and manual.
