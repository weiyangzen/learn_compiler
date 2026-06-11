# Research: sources/lttng-tools/src/common/runas.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/runas.cpp`
- Purpose: implements the privileged/unprivileged “run-as” worker model: marshal commands and file descriptors over a Unix socketpair to a forked helper, temporarily switch credentials, execute filesystem/ELF/filter operations, and return results.
- Important symbols: packed command/result structs (`run_as_data`, `run_as_ret`), command enum `run_as_cmd`, dispatch table `command_properties`, credential transitions `demote_creds()` / `promote_creds()`, worker lifecycle `run_as_create_worker_no_lock()` / `run_as_destroy_worker_no_lock()`, transport stages in `run_as_cmd()` / `handle_one_cmd()`, and public wrappers like `run_as_mkdirat()`, `run_as_openat()`, `run_as_extract_elf_symbol_offset()`, `run_as_generate_filter_bytecode()`.
- Dependencies: many common subsystems: directory handles, Unix socket fd passing, ELF helpers, filter parser/bytecode, credentials/sessiond comms, thread naming, utilities, and POSIX uid/gid/process APIs.
- Integration role: security boundary/helper for operations that must execute with another effective uid/gid while keeping the main process architecture intact.
- Risks/study notes: this file is heavily security- and ABI-sensitive because it serializes packed structs and passes live fds between processes; the worker is forked without `exec`, so post-fork cleanup correctness matters; on `EIO` the master restarts the worker but does not transparently rerun the failed command, so higher-level callers must tolerate a one-command failure window.
