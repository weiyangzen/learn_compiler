# Research: sources/systemtap/stapdyn/dynutil.cxx

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapdyn/dynutil.cxx`
- Shared utility layer for Dyninst tools: runtime library discovery, SELinux diagnostics, exit-status handling, `dlsym` wrappers, and logging/color output.
- `guess_dyninst_rt()` infers `libdyninstAPI_RT.so` from the currently loaded `libdyninstAPI.so` via `dl_iterate_phdr`; `check_dyninst_rt()` validates and exports it through `DYNINST_REWRITER_PATHS`.
- `check_dyninst_sebools()` enforces SELinux prerequisites, especially `deny_ptrace`, `allow_execstack`, and `allow_execmod` for attach mode.
- `check_dyninst_exit()` maps Dyninst termination states to success/failure and emits warnings for signals or ambiguous exits.
- `get_dlsym()` centralizes required/optional symbol lookup semantics and throws `runtime_error` for required failures.
- Logging globals (`stapdyn_log_level`, `stapdyn_suppress_warnings`, `stapdyn_outfile_name`, `color_errors`) back `staplog`, `stapwarn`, `staperror`, `colorize`, and `parse_stap_color`.
- Risks/study notes: `nullstream(NULL)` relies on legacy iostream behavior; environment-variable side effects are essential to correct Dyninst runtime operation; error text in one path reports the wrong env var name when appending fails.
