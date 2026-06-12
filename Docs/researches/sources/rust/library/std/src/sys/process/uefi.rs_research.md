# Research: sources/rust/library/std/src/sys/process/uefi.rs

## Purpose

This file implements UEFI-specific process-like command execution for std. UEFI has no normal OS process model, so `Command::output` loads and starts EFI images while emulating stdio through UEFI protocols.

## Important APIs/Data Structures

Important public types are `Command`, `Stdio`, `ExitStatus`, `ExitStatusError`, `ExitCode`, uninhabited `Process`, `CommandArgs`, and `ChildPipe`. Important helpers include `output`, `resolve_program`, `read_output`, and `env_changes`. The internal module defines `Image`, `PipeProtocol`, `InputProtocol`, and `create_args`.

## Control Flow

`output` resolves the program path, loads an image, sets load options for args, installs stdout/stderr pipe or null protocols, installs stdin, temporarily applies environment changes, starts the image, rolls environment back, then reads captured stdout/stderr buffers. `Image` uses Boot Services to load/start/unload images and updates the system table CRC after stdio replacement.

## Dependencies

The file depends on `r_efi` protocols, UEFI PAL helpers, shared `CommandEnv`, UEFI OS string extensions, filesystem existence checks, environment mutation APIs, and UEFI Boot Services.

## Integration Points

`sys/process/mod.rs` selects this backend on UEFI. `sys/paths/uefi.rs` supplies current directory and path splitting used by `resolve_program`; `sys/pipe/unsupported.rs` makes `ChildPipe` uninhabited for normal pipe APIs.

## Risks

The implementation mutates global environment variables around image execution and must roll them back exactly. Protocol emulation only implements enough simple text I/O for capture/null behavior. `spawn` is unsupported and `Process` is uninhabited, so only `output` works.

## Test/Build Signals

Tests should cover program resolution, args quoting and escaping, stdout/stderr capture, null/inherit stdio, environment rollback on success and failure, status conversion, image unload on drop, and unsupported spawn/cwd paths.
