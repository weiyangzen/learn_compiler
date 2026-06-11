# Research: sources/systemtap/staprun/common.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/common.c`
Purpose: shared runtime support for `staprun`/`stapio`: global option state, CLI parsing, module path resolution, signal setup, close-on-exec wrappers, request framing, and stderr/syslog/color handling.

Important symbols/configuration:
- Global option/state variables such as `verbose`, `target_pid`, `target_namespaces_pid`, `outfile_name`, `attach_mod`, `load_only`, `remote_id`, `relay_basedir_fd`, `monitor`, `color_mode`.
- `parse_args()` owns all command-line parsing and cross-option validation.
- `parse_modpath()` resolves a module argument into `modpath` and canonical `modname`.
- `make_outfile_name()` expands `strftime`-style output names and appends CPU/file-number suffixes.
- `send_request()` packs `type` + payload onto `control_channel`.
- `open_cloexec()`, `openat_cloexec()`, `pipe_cloexec()` try to avoid fd-leak races across `exec`.
- `parse_stap_color()` parses `SYSTEMTAP_COLORS`.

Dependencies:
- `staprun.h` for globals/protocol macros/utilities.
- `../git_version.h` and `../version.h` for `-V` output.
- libc/POSIX APIs: `getopt`, `uname`, `sigaction`, `fcntl`, `open`, `pipe2`, syslog.

Integration role:
- This is the shared control plane state holder. Other files assume these globals are initialized here before loader/relay/control-channel logic runs.
- `send_request()` is the common transport primitive used by both loader and I/O loop code.

Risks:
- Global mutable state makes ordering important; callers rely on `parse_args()` having run first.
- `get_abspath()` uses a static buffer; not thread-safe and later calls overwrite earlier results.
- `case 'r'`: `remote_id` is parsed with `strtoul` into `int`, then checked with `remote_id < 0`; overflow/validation is weak.
- `case 'M'`: invalid interval prints an error but does not immediately `usage()`/exit.
- `pipe_cloexec()` has a visible bug in the fallback path: `set_clexec(pipefd[1] < 0)` passes a boolean instead of `pipefd[1]`.

Study notes:
- The option compatibility checks document the intended runtime modes well.
- `parse_modpath()` distinguishes bare module names from `.ko` paths and rewrites bare names into `/lib/modules/$(uname -r)/systemtap/...`.
