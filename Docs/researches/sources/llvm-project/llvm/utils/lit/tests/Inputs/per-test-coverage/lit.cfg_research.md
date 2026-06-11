# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/per-test-coverage/lit.cfg`
Near-identical to the previous config, except it does not enable coverage in config and instead expects the CLI `--per-test-coverage` flag. It still sets up `execute_external` and preamble commands. Study note: again uses `eval()` on a parameter.
