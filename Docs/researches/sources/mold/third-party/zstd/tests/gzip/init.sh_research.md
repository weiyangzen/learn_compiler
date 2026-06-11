# Research: sources/mold/third-party/zstd/tests/gzip/init.sh

Source group: `group-007453-5f11fb1dec00`
Grouped report: `Docs/researches/groups/group-007453-5f11fb1dec00_research.md`

## `sources/mold/third-party/zstd/tests/gzip/init.sh`
- Purpose: shared GNU-style shell test harness for gzip-compatible tests; sets up an isolated temp directory, shell portability shims, cleanup traps, diff/compare helpers, and PATH/executable aliasing.
- Important symbols/configuration: `Exit`, `warn_`/`fail_`/`skip_`, `returns_`, `compare`, `path_prepend_`, `setup_`, `mktempd_`, `create_exe_shims_`, `gl_shell_test_script_`, `MALLOC_PERTURB_`, `stderr_fileno_`, `EXEEXT`.
- Dependencies/integration: expects `srcdir/init.cfg` optionally, uses `diff`/`cmp`/`sed`/`mktemp`/`gzip`/`dd`/`tr`, and re-execs into a more capable shell when current `/bin/sh` is insufficient; every gzip test sources this and then runs inside a temp subdir.
- Risks/study notes: very portability-heavy and intentionally defensive; shell re-exec, alias-based `.exe` shims, and custom mktemp logic are the key mechanisms to understand first. Random-byte fallback uses system command entropy and gzip output, so failures can be host-specific.
