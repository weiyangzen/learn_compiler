# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-readfile/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-readfile/lit.cfg`
Config decides between internal and external shell using `LIT_USE_INTERNAL_SHELL` and `lit.util.pythonize_bool`, adds `%{python}`, and strips `fake-externals` from `PATH` in external-shell mode so real `mkdir` is used. Purpose is to test `%{readfile:...}` substitution in both execution modes. Risk/study note: behavior depends on ambient `PATH` contents and the env var.
