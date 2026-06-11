# Research: sources/lttng-tools/tests/regression/tools/config-directory/test_config.py.in

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/config-directory/test_config.py.in`
- Purpose: verifies path resolution for sessiond/relayd/consumer/liblttng-ctl runtime artifacts under default and overridden `LTTNG_HOME`, `LTTNG_RUNDIR`, and `LTTNG_UST_CTL_PATH`.
- Important data: `DEFAULT_SUBSTITUTIONS`, `DEFAULT_EXPECTED_PATHS`, and `tests` define the configuration matrix; `MissingDict` allows iterative `.format_map()` expansion of nested placeholders.
- Key logic: `test_config_and_socket_paths()` starts a tracing session, optionally enables kernel tracing, runs a test app, and then validates each expected path as `file`, `socket`, `directory`, or Linux `/dev/shm` object.
- Dependencies: `pwd`, `platform`, `stat`, `tempfile`, `lttngtest`, and an active test environment with sessiond/relayd.
- Integration role: this is a system-layout contract test for multiple daemons plus liblttng-ust naming conventions.
- Risks: mutable dictionaries are updated in place (`substitutions.update(...)`), so deep-copy discipline matters; 32-bit key typo `ustconsumerd32_healh_unix_sock_path` suggests low coverage on that branch; `os.system("find ...")` is debug-only noise.
- Study note: `.in` means build-time substitution for `@LTTNG_SYSTEM_RUNDIR@`.
