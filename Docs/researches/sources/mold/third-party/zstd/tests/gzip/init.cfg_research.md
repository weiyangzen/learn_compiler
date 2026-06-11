# Research: sources/mold/third-party/zstd/tests/gzip/init.cfg

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/gzip/init.cfg`
Purpose: tiny pre-initialization config sourced by `init.sh`.

Important symbols/configuration:
- `stderr_fileno_=9` redirects the harness’s notion of stderr to FD 9.

Dependencies:
- Assumes the surrounding test environment duplicates stderr onto FD 9, matching the comment about `exec 9>&2;` from `Makefile.am`’s `TESTS_ENVIRONMENT`.

Integration role:
- Aligns these shell tests with Automake/GNU test harness conventions for preserving stderr separately.

Risks:
- If the parent harness does not actually open FD 9, downstream diagnostics may misroute or fail.

Study notes:
- Small but important for understanding why the shell tests refer to framework helpers rather than raw stderr handling.
