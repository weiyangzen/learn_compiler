# Research: sources/rustup/rustup-init.sh

## Purpose

`rustup-init.sh` is the portable Unix shell bootstrapper for rustup. It detects the host platform, downloads the matching `rustup-init` binary from `RUSTUP_UPDATE_ROOT`, marks it executable, and runs it with the original installer arguments.

## Important APIs and Data Structures

- `main()` orchestrates dependency checks, architecture detection, download, execution, and cleanup.
- `get_architecture()` maps `uname` OS/CPU data, ELF bitness, libc flavor, endianness, and special cases into Rust target tuples.
- `downloader()` abstracts `curl` and `wget`, including TLS flags, cipher-suite selection, retry handling, and 404 diagnostics.
- `RETVAL` is the script-wide return channel for helper functions that need to return strings in POSIX-like shells.
- Environment inputs include `RUSTUP_UPDATE_ROOT`, `RUSTUP_VERSION`, `RUSTUP_TLS_CIPHERSUITES`, `RUSTUP_CPUTYPE`, and `RUSTUP_INIT_SH_PRINT`.

## Control Flow

The script first ensures required commands exist, computes the architecture tuple, builds an update URL, downloads into a temporary directory, and executes the downloaded installer. Windows tuples receive a `.exe` suffix and an implicit `--default-host` override unless the caller already provided one. If the shell script was piped into `sh` and the installer needs interaction, it connects the installer stdin to `/dev/tty`.

Architecture detection branches by OS, then normalizes CPU names. Linux detection reads the current executable's ELF header for bitness and endianness, detects musl through `ldd`, handles 32-bit userlands on 64-bit kernels, rejects unsupported x32/riscv64 combinations, and warns or aborts for LoongArch ABI mismatches.

## Dependencies

The bootstrapper relies on standard shell commands such as `uname`, `mktemp`, `chmod`, `mkdir`, `rm`, `rmdir`, `head`, `tail`, `grep`, `cut`, and either `curl` or `wget`. Some platform paths use `sysctl`, `/usr/bin/uname`, `isainfo`, `ldd`, `/proc/self/exe`, `/proc/cpuinfo`, and `base64`.

## Integration Points

It forwards all installer options to the downloaded Rust binary, so its help text and parsing must stay aligned with setup mode in the Rust CLI. It is the network bootstrap companion to `sources/rustup/src/bin/rustup-init.rs` and the self-update download roots in `sources/rustup/src/cli/self_update.rs`.

## Risks

Platform detection is security and availability sensitive: a wrong tuple downloads a non-running binary, while weak TLS fallback can reduce transport guarantees. The `/tmp` execution check catches `noexec` mounts but still depends on temporary-directory cleanup. Argument scanning intentionally parses only enough to handle help, quiet mode, and prompt suppression, so help text drift or new setup flags can surprise users.

## Test and Build Signals

Useful signals include shellcheck coverage, `RUSTUP_INIT_SH_PRINT=arch` on supported hosts, curl and wget download paths, old macOS TLS fallback behavior, Linux musl/glibc tuple detection, LoongArch ABI outcomes, piped interactive installs with and without `-y`, and correct 404 messages for unsupported tuples.
