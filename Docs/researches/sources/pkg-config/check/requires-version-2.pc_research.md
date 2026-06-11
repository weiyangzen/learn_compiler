# Research: sources/pkg-config/check/requires-version-2.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/requires-version-2.pc`
Purpose: version-comparison fixture mixing `>=`, `>`, and private `=` constraints; important fields are `Requires: public-dep >= 1 simple > 0` and `Requires.private: private-dep = 1.0.0`. Dependencies: `public-dep.pc`, `simple.pc`, `private-dep.pc`; integration role is a multi-constraint parser/resolver test. Risks/study notes: checks tokenization across multiple package/version pairs on one line.
