# Research: sources/rustup/src/cli/common.rs

## Purpose

`common.rs` collects shared CLI utilities: prompts, formatted update summaries, list output, version/build metadata, error reporting, host compatibility checks, emulation warnings, and dynamic console log-level adjustment.

## Important APIs and Data Structures

- Prompt helpers: `confirm()`, `confirm_advanced()`, `question_str()`, `question_bool()`, and `read_line()`.
- `Confirm` represents yes, no, or advanced install choices.
- `PackageUpdate` distinguishes rustup itself from a toolchain update.
- `show_channel_update()` and `show_channel_updates()` render install/update status.
- `update_all_channels()` updates installed release-channel toolchains concurrently.
- Listing helpers include `list_items()`, `list_toolchains()`, and `list_overrides()`.
- Diagnostics include `version()`, `dump_testament()`, `report_error()`, `ignorable_error()`, `check_non_host_toolchain()`, `warn_if_host_is_emulated()`, and `update_console_filter()`.

## Control Flow

Interactive helpers write prompts to process stdout, flush, read one line, and map input to typed decisions. Update rendering first converts each update result into a banner, style, version, and width, then prints an aligned summary. `update_all_channels()` prefetches manifests for all installed channels, installs updates only when needed or forced, records failures, and returns a failure exit code if any channel update failed.

Listing functions query configuration state, compute active/default labels, and print stable one-column or annotated output. Error reporting chooses backtrace-style formatting when `RUST_BACKTRACE=1` or verbose flags are present, unless disabled by `RUSTUP_NO_BACKTRACE=1`.

## Dependencies

The module depends on formatting crates (`anstyle`, `clap_cargo` styles), async joining, git testament metadata, tracing, `Cfg`, distribution and install types, `Process`, toolchain name types, and utility exit codes.

## Integration Points

`rustup_mode` uses this module for nearly every command path. `self_update` uses prompt, markdown-adjacent reporting, package update summaries, ignorable errors, and emulation warnings. The executable entry point delegates top-level error printing to `report_error()`.

## Risks

Prompt parsing defaults invalid input to negative or default choices, so wording and defaults matter. Update summaries depend on rustc version probing and can report fallback text for missing toolchains. Concurrent manifest prefetch intentionally suppresses prefetch errors, which keeps updates robust but can hide early network signals until installation. Dynamic log filtering must not override explicit `RUSTUP_LOG`.

## Test and Build Signals

Signals include CLI UI snapshots for list/update output, install prompts, quiet and verbose behavior, broken-pipe handling in callers, non-host toolchain rejection, emulation warning suppression under `RUSTUP_CI`, and build metadata output from `dump-testament`.
