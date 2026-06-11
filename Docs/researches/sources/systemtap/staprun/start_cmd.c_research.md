# Research: sources/systemtap/staprun/start_cmd.c

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staprun/start_cmd.c`
- Purpose: start a target command for `staprun -c`, pause it just before real execution becomes observable, and later release it once the tracing module is ready.
- Important symbols: `closefrom()`, `start_cmd()`, `resume_cmd()`, `usr1_interrupt`, `signal_usr1()`, and the `WORKAROUND_BZ467568` path that replaces `ptrace` stop/resume with SIGUSR1 synchronization.
- Dependencies/configuration: globals from `staprun.h` such as `target_cmd`, `target_pid`, `read_stdin`; `wordexp()` for shell-like splitting; fallback `sh -c` path for metacharacter cases; optional legacy `ptrace(PTRACE_TRACEME/PTRACE_DETACH)` path when the workaround is disabled.
- Integration role: this is the bridge between runtime startup and user target execution. `start_cmd()` forks early so the module can know `target_pid`; `resume_cmd()` is called later when the module signals readiness.
- Behavior details: child closes inherited FDs with `closefrom(3)`, parses `target_cmd`, may translate shell-metacharacter cases into `sh -c`, then blocks until parent release. Parent records `target_pid` and, under the workaround, no longer waits for `SIGTRAP`.
- Risks: in the `WRDE_BADCHAR` + `read_stdin` path, `sh_c_argv[2]` is set before `target_cmd` is replaced with the redirected string, so the shell argv appears stale; the synchronization scheme depends on signals and a 60-second alarm rather than a stronger handshake; `closefrom()` relies on `/proc/self/fd` when present and otherwise scans up to `_SC_OPEN_MAX`.
- Study notes: the large comment block is important context. This file exists specifically to avoid older tracing/ptrace interactions that previously corrupted signals or crashed kernels.
