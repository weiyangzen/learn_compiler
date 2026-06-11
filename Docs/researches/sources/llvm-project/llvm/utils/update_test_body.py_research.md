# Research: sources/llvm-project/llvm/utils/update_test_body.py

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/update_test_body.py`
- Purpose: rebuilds the generated body of split-file-based elaborated tests by extracting a `gen` part, running it, and replacing everything after the generator marker with stdout.
- Key symbols/config: `cd` context manager, `process`, `--shell`; recognizes `--- gen` and stops at the next part separator or `.endif`.
- Dependencies/integration: depends on external `split-file` and shell execution of a generated `gen` script; tweaks environment with `CCC_OVERRIDE_OPTIONS` and `PWD`.
- Risks/study notes: assumes a very specific test structure; rewrites the file with plain text output rather than preserving original formatting details; `--shell` is a manual debugging escape hatch.
