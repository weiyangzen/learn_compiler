# Research: sources/mold/third-party/zstd/tests/gzip/gzip-env.sh

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/gzip/gzip-env.sh`
Purpose: regression test for the obsolete `GZIP` environment variable handling during decompression.

Important symbols/configuration:
- Sources `init.sh` and prepends current directory to `PATH` so local `gzip` wrapper is used.
- Builds a tiny fixture: plaintext `exp`, compressed file `in`, output `out`, stderr `err`.
- Reject list in `badopt` covers options that must not be accepted from `GZIP`.
- Accept list in `goodopt` covers benign/default-tuning flags that should still work.

Dependencies:
- Shared shell harness from `init.sh` (`framework_failure_`, `compare`, `Exit`, `path_prepend_`).
- `gzip` CLI behavior compatible with env-var parsing.

Integration role:
- Confirms zstd’s gzip emulation matches GNU gzip’s restricted treatment of `GZIP` env options, especially around safety-sensitive flags like output routing and force/decompress mode.

Risks:
- Depends on exact env-option parsing semantics.
- Only checks decompression path (`gzip -d`); compression-side env behavior is out of scope here.
- Comment notes it is intentionally not run by default.

Study notes:
- The script is mostly a policy test: “which env-provided options are legal”.
- Failures here likely indicate CLI-compatibility regressions rather than compression bugs.
