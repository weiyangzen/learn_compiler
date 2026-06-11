# Research: sources/systemtap/interactive-notebook/codemirror/lib/stap.js

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/codemirror/lib/stap.js`
Purpose: CodeMirror simple-mode lexer for SystemTap syntax highlighting. Important rules cover comments, embedded C `%{...%}`, numeric/string literals, keywords, macros/at-words, variables, operators, and editor metadata (`closeBrackets`, fold, indentation); dependencies are CodeMirror core and `addon/mode/simple`. Integration role: provides both notebook-cell and file editor language mode registration under `text/x-systemtap` / `text/systemtap`. Risks/study notes: the grammar is regex-based and intentionally approximate, so nested/edge-case language constructs can be mis-highlighted.
