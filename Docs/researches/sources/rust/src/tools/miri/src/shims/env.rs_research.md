# Research: sources/rust/src/tools/miri/src/shims/env.rs

## Purpose

`shims/env.rs` manages interpreted environment variables and process/thread identifiers. It abstracts Unix and Windows environment representations, initializes them from `MiriConfig`, and provides helpers for shims that read environment variables or need deterministic process/thread IDs.

## Important APIs/Data Structures

- `EnvVars<'tcx>` has variants `Uninit`, `Unix(UnixEnvVars<'tcx>)`, and `Windows(WindowsEnvVars)`.
- `EnvVars::init` builds the target environment from configured host env, forwarded variables, and explicit set variables.
- Accessors `unix`, `unix_mut`, `windows`, and `windows_mut` expose platform-specific environment state.
- `EvalContextExt::get_env_var`, `get_pid`, `get_tid`, and `get_thread_id_from_linux_tid` serve shim code.
- `VisitProvenance` is implemented so environment storage participates in provenance GC.

## Control Flow

Initialization starts with an empty map. It forwards all configured environment variables when host communication is allowed, or only names listed in `forwarded_env_vars` otherwise. Explicit `set_env_vars` override or add entries. The map is converted into a Unix or Windows environment representation based on the target OS; OS-less targets remain `Uninit`.

`get_env_var` dispatches to the active platform representation and returns `None` for uninitialized environments. `get_pid` returns the host PID when isolation is disabled and a deterministic `1000` otherwise. Unix `get_tid` models TID as PID plus Miri `ThreadId`; Linux/Android reverse lookup subtracts the PID and validates the thread ID.

## Dependencies

The file depends on platform-specific shim modules `UnixEnvVars` and `WindowsEnvVars`, `MiriConfig`, `FxHashMap`, `OsStr`/`OsString`, target OS metadata, thread IDs, isolation state through `machine.communicate`, and provenance visiting.

## Integration Points

`MiriMachine::late_init` calls `EnvVars::init`. Unix extern static initialization uses the Unix `environ` pointer. Environment-reading shims call `get_env_var`, and process/thread shims use `get_pid`, `get_tid`, and Linux TID reverse mapping. Provenance GC visits environment state via `MiriMachine::visit_provenance`.

## Risks

Forwarding behavior depends on isolation settings; accidental forwarding can leak host nondeterminism into isolated runs. Platform accessors use `unreachable!` for wrong-platform access, so callers must guard target OS correctly. The deterministic PID/TID model is simple and may not match every OS detail, but keeps tests reproducible. Linux TID reverse lookup only applies to Linux/Android targets.

## Test/Build Signals

Tests should cover environment forwarding versus isolation, explicit environment overrides, Unix `environ` setup, Windows environment retrieval, OS-less uninitialized behavior, deterministic and host PID modes, TID mapping for multiple threads, and provenance GC with environment pointers.
