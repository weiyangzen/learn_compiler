# Research: sources/llvm-project/llvm/test/TestRunner.sh

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/TestRunner.sh`
Purpose: compatibility wrapper for the old test entrypoint. Important symbols/config: prints a deprecation warning and `exec`s `llvm-lit "$@"`. Dependencies/integration: depends on `llvm-lit` being in `PATH`; keeps legacy scripts working while delegating to the real runner. Risks/study notes: no fallback if `llvm-lit` is missing.
