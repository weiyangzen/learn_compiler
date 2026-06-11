# Research: sources/mold/third-party/xxhash/tests/unicode_lint.sh

Source group: `group-007426-fc6d15f0bac5`
Grouped report: `Docs/researches/groups/group-007426-fc6d15f0bac5_research.md`

## `sources/mold/third-party/xxhash/tests/unicode_lint.sh`
Purpose: shell lint that fails if any `.c` or `.h` files under selected xxHash source/test directories contain non-ASCII bytes.

Important symbols/configuration:
- `dirs=(./ ./cli ./tests ./tests/bench ./tests/collisions)` hard-codes scan scope.
- Intended entrypoint is `make lint-unicode`, not direct execution.
- Uses `grep -P -n "[^\x00-\x7F]"` to detect Unicode and `find ... -regex '.*\.\(c\|h\)$'` to select files.

Dependencies:
- Assumes Bash, `find`, `grep` with PCRE support, and `expr`.
- Relies on `BASH_SOURCE[0]` and `cd ${SCRIPT_DIR}/..` to normalize to the project root.

Integration role:
- Enforces an ASCII-only source policy for C headers/sources, likely to avoid encoding issues in toolchains and generated diffs.

Risks:
- `grep -P` is not universally available; portability is weaker on some platforms.
- Unquoted expansions like `cd ${SCRIPT_DIR}/..` and `find ${dir}` would be fragile with spaces, though repo paths likely avoid them.
- The script emits both matching lines and `file: FAIL` markers, which is useful but somewhat noisy.

Study notes:
- The control flow is deliberately minimal: accumulate a `pass` boolean, scan each directory, and exit `0` or `1`.
- This is policy tooling, not build logic; failures indicate style/compliance rather than semantic breakage.
