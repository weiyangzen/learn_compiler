# Research: sources/rust/compiler/rustc_session/src/config/print_request.rs

## Purpose

This module parses and validates `--print` requests, including stable/unstable gating and optional output paths.

## Important APIs/Data Structures

`PrintRequest` contains a `PrintKind`, an `OutFileName`, and an optional argument. `PrintKind` enumerates supported print requests such as `cfg`, `target-list`, `target-features`, `sysroot`, `link-args`, `target-spec-json`, `check-cfg`, and backend capability probes.

`PrintKind::name`, `is_stable`, and `from_str` define the string interface. `PRINT_HELP` builds help text from all variants.

## Control Flow

`collect_print_requests` first converts `-C target-cpu=help` and `-C target-feature=help` into print requests and clears the codegen options. It then parses every `--print` value, splits optional `=FILE`, handles the special `backend-has-mnemonic:ARG` form, checks stability, rejects unknown requests with a help diagnostic, and prevents multiple print requests from writing to the same real path.

Unstable print kinds require `-Z unstable-options` through `check_print_request_stability`.

## Dependencies

The module depends on `LazyLock`, `FxHashSet`, `EarlyDiagCtxt`, `CodegenOptions`, `OutFileName`, `UnstableOptions`, `nightly_options`, `split_out_file_name`, `getopts`, and the `AllVariants` macro.

## Integration Points

`config.rs::build_session_options` calls `collect_print_requests` after codegen options are parsed. The returned requests drive later compiler behavior for informational outputs and file emission.

## Risks

Adding a `PrintKind` requires updating its string name and stability classification. Duplicate output path checks are important because different compiler components produce print outputs independently. Unknown request help filters unstable choices on non-nightly, so stability drift affects diagnostics.

## Test/Build Signals

No local tests are present. UI tests for `--print` behavior and help output likely cover this module.
