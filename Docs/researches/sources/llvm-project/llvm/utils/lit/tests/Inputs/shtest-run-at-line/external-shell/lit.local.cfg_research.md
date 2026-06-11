# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-run-at-line/external-shell/lit.local.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/shtest-run-at-line/external-shell/lit.local.cfg`
Overrides the suite to external shell and adds substitution `%{cmds-with-newlines}` containing a multi-line pipeline plus `false`. Purpose is testing how RUN-line locations are annotated when substitutions themselves inject newlines. No dependencies beyond `lit.formats`.
