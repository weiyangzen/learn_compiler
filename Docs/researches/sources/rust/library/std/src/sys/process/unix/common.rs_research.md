# Research: sources/rust/library/std/src/sys/process/unix/common.rs

## Purpose
Provides the shared Unix process command model used by the platform-specific Unix backends. It owns command arguments, environment overrides, working directory, credential changes, stdio setup, process group/session settings, Linux pidfd request state, `pre_exec` closures, output pipe draining, and process id helpers.

## Important APIs and Data Structures
Key types are `Command`, `Stdio`, `ChildStdio`, `ChildPipes`, `ProgramKind`, `ExitCode`, `CommandArgs`, and the `ChildPipe` alias. `Command` stores C-compatible program/argv data through `CStringArray`, tracks NUL conversion failures through `saw_nul`, and exposes getters consumed by `unix.rs`, `fuchsia.rs`, `vxworks.rs`, and `unsupported.rs`.

## Control Flow
`Command::new` classifies the program, converts it to `CString`, and seeds argv. Builder methods mutate args, env, cwd, ids, groups, chroot, pgroup, setsid, and stdio. `setup_io` resolves parent/child stdio by calling `Stdio::to_child_stdio`, which duplicates low stdio fds when necessary, opens null devices, or creates pipes. `read_output` polls stdout and stderr pipes concurrently until one reaches EOF, then drains the other.

## Dependencies
Depends on libc process constants, Unix fd traits, `FileDesc`, `File`, `OpenOptions`, `pipe`, command environment helpers, and `cvt_r`. Android has local `sigemptyset` and `sigaddset` shims for older dynamic-link behavior.

## Integration Points
Re-exported by `unix/mod.rs` as the common `std::process` Unix substrate. Platform backends call `capture_env`, `get_argv`, `get_program_cstr`, stdio setup, and process attribute getters.

## Risks
NUL-containing data is represented by placeholders until spawn/exec returns `InvalidInput`; call sites must check `saw_nul`. Stdio fd shuffling can corrupt descriptors if low fds are not duplicated, so the low-fd special case is important. `pre_exec` closures are unsafe because they run in a forked child.

## Test and Build Signals
Covered by `common/tests.rs` for process masks, process groups, setsid, `ProgramKind`, and Unix exit status assumptions. Build coverage depends on target cfgs for `/dev/null`, Android signal shims, Fuchsia null stdio, and Linux pidfd fields.
