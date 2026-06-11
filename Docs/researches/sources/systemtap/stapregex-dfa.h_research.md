# Research: sources/systemtap/stapregex-dfa.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-dfa.h`
- Declares the tagged DFA data structures and public compilation/emission APIs.
- Important types: `map_item` for tag-state coordinates, `tdfa_insn`/`tdfa_action` for transition side effects, `arc_priority`, `kernel_point`, `span`, `state`, and `dfa`.
- `dfa` stores the original NFA, linked-list state set, tag bookkeeping (`nmapitems`, `ntags`), initializer/finalizer actions, and outcome snippets.
- Public API is small: constructor/destructor, `emit`, `emit_action`, `emit_tagsave`, pretty-printers, and `stapregex_compile`.
- Integration role: this header is the contract between regex parsing/tree compilation and C-code emission.
- Study note: the linked-list state representation and explicit action lists explain why the implementation can cheaply append states but pays more in equivalence searches.
