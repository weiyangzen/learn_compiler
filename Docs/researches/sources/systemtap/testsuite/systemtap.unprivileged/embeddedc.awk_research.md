# Research: sources/systemtap/testsuite/systemtap.unprivileged/embeddedc.awk

Source group: `group-007671-f800333e123c`
Grouped report: `Docs/researches/groups/group-007671-f800333e123c_research.md`

## `sources/systemtap/testsuite/systemtap.unprivileged/embeddedc.awk`
Purpose: AWK parser that scans tapset source, prints normalized function prototypes, and classifies each function as `unprivileged`, `myproc-unprivileged`, `privileged`, or `no embedded C`. Important symbols/state are `isfunc`, `block`, `embedded`, `unprivileged`, `myproc_unprivileged`, and helper `finish_function()`.  
Dependencies/integration: relies on regex matching of SystemTap tapset syntax, embedded C delimiters (`%{ %}` and `%(` `% )`), and comment markers `/* unprivileged */`. Risks/study notes: block counting is heuristic and line-oriented, so malformed nesting or unusual formatting could misclassify functions; it is effectively a lightweight parser, not a full grammar.
