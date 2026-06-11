# Research: sources/systemtap/interactive-notebook/stap-jupyter-install.in

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/interactive-notebook/stap-jupyter-install.in`
Purpose: installer/remover for the kernel package, lab extension, and LSP config. Important behavior is dependency installation via `mamba` or `pip`, kernelspec installation, local copy/install of `isystemtap`, optional npm-based labextension link, and conditional LSP config installation or container-mode setup; dependencies are `python`, `pip`, `jupyter`, optionally `mamba`, `npm`, and `stap --help` output. Integration role: this is the user-facing setup path for notebook functionality. Risks/study notes: it installs into per-user directories, mixes Python packaging/tooling models, and assumes certain Jupyter CLI/layout conventions.
