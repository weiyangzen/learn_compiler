# Research: sources/systemtap/stapdyn/mutator.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/mutator.cxx`
- Implements the top-level Dyninst session driver: module loading, target creation/attach, callback registration, session init/exit, signal handling, and runtime event loop.
- Global static callback shims (`g_*`) demultiplex Dyninst callbacks to all active `mutator` instances because Dyninst callback registration lacks user context.
- `load()` `dlopen`s the stap module, uses `find_dynprobes()` to discover required instrumentation, and conditionally registers callbacks for library loads, fork, exec, exit, and thread events based on probe flags.
- `create_process()` and `attach_process(pid_t)` create the main `mutatee`, inject the stap DSO, and trigger initial instrumentation; command parsing uses `wordexp`, with fallback to `/bin/sh -c`.
- `run_module_init()` and `run_module_exit()` negotiate between shared-memory-capable modules (`stp_dyninst_shm_*`) and older in-target session init/exit entrypoints.
- `run()` performs main-loop waiting using Dyninst notification FD + `ppoll` on newer versions or blocking `waitForStatusChange()` otherwise, while honoring external signals.
- Risks/study notes: `wordexp` error handling is restrictive; exit probes are run locally in the mutator as a workaround, so context differs from true target execution; signal handling depends on constructor-installed global handlers and a shared mutator list.
