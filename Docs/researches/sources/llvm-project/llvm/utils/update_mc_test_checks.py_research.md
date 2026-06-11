# Research: sources/llvm-project/llvm/utils/update_mc_test_checks.py

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/update_mc_test_checks.py`
- Purpose: regenerates checks for `llvm-mc` assembler/disassembler tests, treating individual non-comment source lines as micro-tests and optionally deduplicating/sorting them.
- Key symbols/config: `mc_LIKE_TOOLS`, `SUBSTITUTIONS`, `invoke_tool`, `parse_token_defs`, `expand_insts`, `getStdCheckLines`, `getErrCheckLines`, `--unique`, `--sort`, `--default-march`. Supports `.s` and `.txt` modes with different comment markers.
- Dependencies/integration: uses `UpdateTestChecks.common` for prefix parsing/generalization; shells out once per test line per RUN line, so performance scales with input cardinality.
- Risks/study notes: heavy shell-string composition with `shell=True`; token-template parsing is indentation-sensitive; per-line output uniquing can discard conflicting prefix/output pairs, so subtle multi-RUN semantics need careful review.
