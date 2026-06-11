# Research: sources/systemtap/interactive-notebook/Makefile.am

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/Makefile.am`
Purpose: automake install rules for the Jupyter/interactive-notebook subtree. Important behavior is installing launcher scripts into `bindir`, copying notebooks/docs/kernel assets/tests into `$(pkgdatadir)/interactive-notebook`, and generating `isystemtap/constants.py` from `VERSION`, `pkgdatadir`, and `prefix`. Integration role: packages both runtime Python assets and the JupyterLab extension bundle. Risk/study note: brace globs in shell loops assume shell support during install commands.
