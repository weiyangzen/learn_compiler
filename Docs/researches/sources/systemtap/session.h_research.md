# Research: sources/systemtap/session.h

Source group: `group-007661-99c1a5e87bd4`
Grouped report: `Docs/researches/groups/group-007661-99c1a5e87bd4_research.md`

## `sources/systemtap/session.h`
- Purpose: declaration hub for `systemtap_session`, related error/interrupt types, statistics metadata, and much of the translator’s shared session state.
- Important symbols: `systemtap_session` fields cover CLI inputs, kernel/runtime config, probe/function/global collections, cache/tempdir state, client/server settings, remote sessions, diagnostics, and feature toggles; `parse_error`, `exit_exception`, `interrupt_exception`; `statistic_decl`.
- Dependencies/config: includes `privilege.h`, `staputil.h`, `stringtable.h`, libdw, NSS-related types via other headers, and many forward declarations to avoid full includes.
- Integration role: primary cross-module state contract used throughout passes 1-5 and supporting utilities; many subsystems depend on its fields being initialized exactly as documented by comments.
- Risks/study notes: the class is large and mutable, with many invariants enforced only by constructor comments; private copy/assign are disabled except for a special clone constructor, so ownership/lifetime rules are manual; header comments explicitly warn that ctor and field list must stay in sync.
