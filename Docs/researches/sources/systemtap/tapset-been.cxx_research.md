# Research: sources/systemtap/tapset-been.cxx

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/tapset-been.cxx`
- Purpose: implements synthetic tapsets for `begin`, `end`, `error`, and `never`.
- Important symbols/config:
  - Tokens: `TOK_BEGIN`, `TOK_END`, `TOK_ERROR`, `TOK_NEVER`.
  - `be_derived_probe` stores `type` and numeric `priority`; sort comparator orders probes globally by priority.
  - `be_derived_probe_group` emits generated C arrays/functions to invoke handlers during module init/exit.
  - `never_derived_probe` intentionally never joins a group, so it is parsed/elaborated but never emitted/executed.
- Dependencies:
  - Core translator/session types: `derived_probe`, `generic_dpg`, `translator_output`, `match_node`.
  - Generated code uses session-state constants like `STAP_SESSION_STARTING`, `STOPPING`, `ERROR`.
- Integration role:
  - `register_tapset_been()` binds parser patterns for plain and numeric-priority forms.
  - `emit_module_init()` runs `BEGIN` probes at registration time; `emit_module_exit()` runs `END` then `ERROR`.
  - `sort_for_bpf()` splits grouped probes into begin/end/error vectors for the BPF backend.
- Risks:
  - BEGIN/END/ERROR probes share one sorted array and are filtered by type at runtime; ordering across categories is deterministic by priority but intermixed in storage.
  - BEGIN probe failures do not abort registration; comments note errors are handled later through ordinary shutdown/error paths.
- Study notes:
  - This file is mostly about code generation, not runtime logic.
  - The privilege model is intentionally relaxed: these probes skip extra privilege assertions.
