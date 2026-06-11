# Research: sources/llvm-project/llvm/utils/update_llc_test_checks.py

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/update_llc_test_checks.py`
- Purpose: regenerates `FileCheck` assertions for `llc`-driven LLVM IR and `.mir` tests, handling both assembly output and MIR output paths from a single test file.
- Key symbols/config: `LLC_LIKE_TOOLS`, `update_test`, `common.FunctionTestBuilder`, `mir.build_function_info_dictionary`, `--llc-binary`, `--tool`, `--default-march`. It parses RUN lines, infers triple from IR or `-mtriple`/`-march`, chooses ASM vs MIR vs `-debug-only=isel` handling, and rewrites checks in place.
- Dependencies/integration: heavily coupled to `UpdateTestChecks.common`, `UpdateTestChecks.mir`, and dynamically imported `asm`/`isel` handlers; invoked via `common.itertests` across many test files.
- Risks/study notes: multiple prefixes are parsed but comments note only the last prefix is effectively commoned; same prefix used for ASM and MIR is treated as conflict and zeroed out; correctness depends on RUN line shape and target triple inference.
