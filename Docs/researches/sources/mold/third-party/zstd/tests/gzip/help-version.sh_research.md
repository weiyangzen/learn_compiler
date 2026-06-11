# Research: sources/mold/third-party/zstd/tests/gzip/help-version.sh

Source group: `group-007452-846bebb9ac48`
Grouped report: `Docs/researches/groups/group-007452-846bebb9ac48_research.md`

## `sources/mold/third-party/zstd/tests/gzip/help-version.sh`
Purpose: broad shell harness checking `--help`/`--version` behavior and basic invocation sanity across many command names, including gzip-related wrappers like `zcat`, `zdiff`, and `zgrep`.

Important symbols/configuration:
- Requires external env: `built_programs`, `VERSION`, `PACKAGE_BUGREPORT`.
- Sets many `expected_failure_status_*` values for `/dev/full` redirection cases and command-specific nonzero success conventions.
- Defines numerous `*_setup()` functions to create valid arguments per program.
- Uses a temp working directory and canned gzip fixtures (`zin.gz`, `bigZ-in.Z`, etc.).

Dependencies:
- `init.sh` harness helpers.
- A broader GNU-style tool suite in `built_programs`; this script is more generic than zstd-specific.
- Standard shell utilities: `env`, `sed`, `grep`, `mkdir`, `cp`, `rm`, `type`, `/dev/full`.

Integration role:
- Serves as a compatibility/packaging-style test script reused from GNU tooling, with zstd gzip wrappers participating as part of a larger executable set.
- Validates not just successful `--help`/`--version`, but also bug-report text presence, disk-full exit codes, locale handling, and minimal real-command operation.

Risks:
- Highly environment-sensitive: depends on many programs, expected exit codes, locale availability, `/dev/full`, and injected env vars.
- Much of the script targets non-gzip tools, so only part of it is directly relevant to zstd’s gzip mode.
- Not referenced by the provided `Makefile`, so it may be opt-in or used by another harness.

Study notes:
- For zstd-focused reading, prioritize `zcat_setup`, `gunzip_setup`, `zmore_setup`, `zless_setup`, `znew_setup`, `zgrep_setup`, and the generic `--help`/`--version` checks.
- The script doubles as documentation of expected CLI/packaging conventions.
