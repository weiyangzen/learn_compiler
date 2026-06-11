# Research: sources/llvm-project/llvm/test/tools/llvm-cov/showTemplateInstantiations.cpp

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cov/showTemplateInstantiations.cpp`
- Purpose/role: Tests template-instantiation display, name filtering, HTML rendering, jump links, `-show-instantiations=false`, and report dump grouping.
- Key content: Templated `func<T>` instantiated for `int` and `bool`; checks distinguish aggregate body coverage, per-instantiation sections, filtered output, and HTML function headers. Final report dump expects `InstantiationGroup` entries.
- Risks/study notes: Dense but valuable specimen for instantiation-aware coverage views. Sensitive to mangled names and to whether non-instantiation lines are retained under filtering.
