# Research: sources/pkg-config/check/public-dep.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/public-dep.pc`
Purpose: public dependency target fixture; important fields are `Requires.private:` empty, `Libs: -lpublic-dep`, and include path. Dependencies: none; integration role is the package referenced via `Requires` from several fixtures. Risks/study notes: explicit empty `Requires.private` helps test normalization.
