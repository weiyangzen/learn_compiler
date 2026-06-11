# Research: sources/perfetto/.github/workflows/fuzzer-tests.yml

Source group: `group-007456-2716cd3f66c2`
Grouped report: `Docs/researches/groups/group-007456-2716cd3f66c2_research.md`

## `sources/perfetto/.github/workflows/fuzzer-tests.yml`
- Purpose: reusable CI workflow ensuring fuzzers build and can execute one iteration.
- Key symbols/deps: GN args enable `is_fuzzer=true is_asan=true`; builds `fuzzers`; then finds `*_fuzzer` executables and runs each with `-runs=1`.
- Integration/risk/study: this is build/smoke coverage only, with real fuzzing delegated to OSS-Fuzz; visible risk is reliance on `${OUT_PATH}` in the loop without showing where it is set in this file.
