# Research: sources/systemtap/stapdyn/stapdyn.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/stapdyn.cxx`
- CLI entrypoint for the Dyninst-backed SystemTap loader/runner.
- Parses `-c`, `-x`, `-v`, `-w`, `-o`, `-C`, `-V`, `-h`; module path is the first non-option, remaining arguments become `-G`-style module globals.
- Initializes `color_errors` based on stderr TTY and `TERM`, and prints a combined SystemTap/Dyninst version string using `VERSION`, `DYNINST_*`, and `STAP_EXTENDED_VERSION`.
- Runtime preflight requires `check_dyninst_rt()` and `check_dyninst_sebools(pid != 0)`.
- Main integration is simple: create `mutator`, `load()` the module, optionally `create_process()` or `attach_process()`, then `run()` and return `exit_status()`.
- Risks/study notes: mutually exclusive `-c` and `-x` are enforced, but absence of both is allowed, meaning the session can run with only non-process probes and wait for a signal.
