# Research: sources/systemtap/interactive-notebook/codemirror/package.json

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/codemirror/package.json`
Purpose: package manifest for the JupyterLab highlighting extension. Important configuration is package identity, `main: lib/plugin.js`, `jupyterlab.extension: true`, GPLv2+ license, and dependencies on `@jupyterlab/codemirror` plus `ls`. Integration role: drives npm install/build/link workflows used by `stap-jupyter-install`. Study note: dependency pinning is very loose (`*`), so frontend compatibility may vary by JupyterLab version.
