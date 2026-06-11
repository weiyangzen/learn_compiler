# Research: sources/llvm-project/llvm/utils/lit/tests/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/lit.cfg`
Main lit test-suite configuration. Important pieces: internal-shell `ShTest`, `.py` suffixes, exclusion of `Inputs`, dynamic `PYTHONPATH` setup so tests can import `lit`, `PYTHONNOUSERSITE=1` to avoid user-installed lit shadowing, `%{lit}` and `%{lit-no-order-opt}` substitutions that force stable ordering and clear `FILECHECK_OPTS`, optional coverage env setup, feature detection for per-test timeout support via a subprocess probe, platform feature fallbacks when `llvm_config` is absent, and prepending `Inputs/fake-externals` to `PATH` to ensure lit’s internal builtins are used. Integration role is the backbone of the whole lit self-test suite. Risk/study note: many tests depend on the exact substitutions and environment sanitization defined here.
