# Research: sources/systemtap/testsuite/systemtap.examples/keyword-index.html

Source group: `group-007669-fad796f0189e`
Grouped report: `Docs/researches/groups/group-007669-fad796f0189e_research.md`

## `sources/systemtap/testsuite/systemtap.examples/keyword-index.html`
- Purpose: static documentation/index page for `systemtap.examples`, organized by keyword rather than by directory; it advertises “systemtap version 5.5”.
- Important structure/configuration: HTML 4.01 Transitional, stylesheet `html/systemtap.css`, shared image assets, a top-level keyword summary with anchor counts, then repeated `<h3>` keyword anchors followed by `<ul>` entries linking to `.stp` scripts and companion `.txt` usage files.
- Dependencies: relative links to many example scripts, text files, CSS, and images; external links point at `sourceware.org/systemtap`.
- Integration role: acts as a generated or maintained catalog for the examples subtree, helping users and tests/docs consumers discover scripts by feature area such as `BPF`, `TRACEPOINT`, `PROMETHEUS`, `GURU`, etc.
- Risks: clearly hand-maintained or generated from external metadata, so counts/links/descriptions can drift; uses old HTML patterns (`<font>`, nested `<a>` tags, transitional doctype); any file rename in examples breaks navigation here.
- Study notes: the file is effectively a taxonomy of the examples suite. It also exposes which scripts are treated as “best” examples and which features SystemTap wants to showcase in tests/docs.
