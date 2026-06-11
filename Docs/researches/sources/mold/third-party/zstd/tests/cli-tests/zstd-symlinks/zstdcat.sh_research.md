# Research: sources/mold/third-party/zstd/tests/cli-tests/zstd-symlinks/zstdcat.sh

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/cli-tests/zstd-symlinks/zstdcat.sh`
- Purpose: smoke test for `zstdcat` behavior when invoked through installed symlinks and a freshly created local symlink.
- Key symbols/config: simple `set -e`; calls `zstdcat` with different `.zst`/plain argument combinations, then `ln -s $(which zstd) ./zstdcat`.
- Dependencies/integration: relies on `run.py` having placed symlinked zstd binaries on `PATH`, and on test fixture files like `hello.zst`, `world.zst`, `hello`, `world`.
- Risks/study notes: uses `which zstd` and shell word splitting; assumes POSIX `sh` plus symlink support.
