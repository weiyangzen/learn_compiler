# Research: sources/rust/src/tools/rustfmt/src/bin/main.rs

## Purpose
This is the main `rustfmt` CLI entrypoint. It parses command-line options, loads configuration, formats stdin or files, emits reports, and returns process exit codes.

## Important APIs/Data Structures
Key types are `Operation`, `OperationError`, `HelpOp`, and `GetOptsOptions`. `GetOptsOptions` implements `CliOptions` to apply parsed CLI values to `Config`. Helper functions include `make_opts`, `determine_operation`, `execute`, `format_string`, `format`, `format_and_emit_report`, and parsers for edition, style edition, and emit modes.

## Control Flow
`main` installs the rustc ICE hook, initializes tracing from `RUSTFMT_LOG`, builds getopts definitions, executes the requested operation, flushes stdout, and exits. `determine_operation` handles help, version, config printing, stdin mode, or file formatting. Formatting paths load config, build a `Session`, call `Session::format`, emit warnings, and derive exit status from operational, parsing, diff, and check errors.

## Dependencies
It depends on rustfmt library APIs, `getopts`, `anyhow`, `thiserror`, `tracing-subscriber`, term color support, std I/O/path/env, and `rustc_driver` from the sysroot.

## Integration Points
`Cargo.toml` maps the `rustfmt` binary here. `build.rs` provides version metadata included by `print_version`. `cargo-fmt` invokes the sibling `rustfmt` binary.

## Risks
CLI precedence is complex, especially for style edition, version, config files, and inline config. Nightly-only flags must be rejected correctly on stable. Stdin supports only selected emit modes.

## Test/Build Signals
Inline unit tests focus on style-edition precedence. Broader CLI, config, stdin, check-mode, and fixture tests validate runtime behavior.
