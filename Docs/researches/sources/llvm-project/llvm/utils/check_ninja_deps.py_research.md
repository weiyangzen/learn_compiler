# Research: sources/llvm-project/llvm/utils/check_ninja_deps.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/check_ninja_deps.py`
Purpose: Static checker for missing formal dependencies in `build.ninja` by comparing Ninja’s declared graph (`ninja -t graph`) against discovered include dependencies (`ninja -t deps`). Important symbols are `toposort` and `ancestors`, which compute transitive ancestry over a `pygraphviz.AGraph`; integration is directly with Ninja build directories. Risks: assumes the graph is a DAG, uses ad hoc parsing of `ninja -t deps`, and only detects generated-file ancestry mismatches visible in those two Ninja outputs.
