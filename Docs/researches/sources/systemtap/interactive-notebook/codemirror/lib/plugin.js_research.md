# Research: sources/systemtap/interactive-notebook/codemirror/lib/plugin.js

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/codemirror/lib/plugin.js`
Purpose: frontend JupyterLab plugin that registers `.stp` files and forces notebook code cells into SystemTap or Python mode based on the first-line magic. Important symbols are `registerStapFileType`, `highlightStapCell`, and the `autoStart` plugin requiring `INotebookTracker`; dependencies are JupyterLab notebook/cell APIs and the local `stap` CodeMirror mode. Integration role: keeps notebook editors usable for mixed `%%python` / SystemTap workflows. Risks/study notes: mode detection only inspects line 0, and it mutates CodeMirror options on tracker events rather than through a model abstraction.
