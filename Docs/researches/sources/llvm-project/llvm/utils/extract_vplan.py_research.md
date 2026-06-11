# Research: sources/llvm-project/llvm/utils/extract_vplan.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/extract_vplan.py`
Purpose: Extracts VPlan DOT graphs from vectorizer debug output and optionally renders them to PNG via Graphviz `dot`. Important behavior is regex capture of `digraph VPlan { ... }`, extraction of a name fragment from `VF=...,UF...`, and branching between `.dot` and `.png` outputs; integration is via stdin-fed debug logs. Risks: regex/name parsing is brittle and raises hard failures if expected metadata is absent.
