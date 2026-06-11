# Research: sources/mold/third-party/zstd/tests/gzip/hufts.sh

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/gzip/hufts.sh`
Purpose: regression test for invalid compressed data handling, specifically a historical misbehavior in gzip decompression.

Important symbols/configuration:
- Expected stderr text is normalized into `exp`.
- Runs `gzip -dc "$abs_srcdir/hufts-segv.gz"` and requires exit status `1`.
- Verifies stdout is empty and stderr matches after filename-prefix normalization with `sed`.

Dependencies:
- `init.sh` helpers and `abs_srcdir`.
- External fixture `hufts-segv.gz`.

Integration role:
- Protects the gzip frontend’s error reporting and failure mode on corrupt input, not just crash-freedom.

Risks:
- Depends on exact stderr wording after filename prefix stripping.
- External fixture content is not shown here, so only the harness behavior is visible.

Study notes:
- This script is stricter than a simple nonzero-exit test: it also constrains emitted output and user-facing diagnostics.
