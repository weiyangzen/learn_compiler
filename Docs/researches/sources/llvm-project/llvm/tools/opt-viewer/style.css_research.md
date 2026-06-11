# Research: sources/llvm-project/llvm/tools/opt-viewer/style.css

Source group: `group-007219-916299e319fb`
Grouped report: `Docs/researches/groups/group-007219-916299e319fb_research.md`

## `sources/llvm-project/llvm/tools/opt-viewer/style.css`
Purpose: shared stylesheet for generated `opt-viewer` HTML, including base table/layout rules and Pygments token colors.  
Important symbols/config: class families like `.column-entry-*`, `.source`, `.expanded`, coverage/tooltip styles, and appended Pygments theme rules.  
Integration/risk/study notes: UI semantics in `opt-viewer.py` depend on these exact class names; visual behavior is static and tightly coupled to hard-coded HTML structure.
