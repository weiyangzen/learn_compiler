# Research: sources/rust/src/tools/rust-installer/src/scripter.rs

## Purpose

Implements the `script` subcommand and the shared script-generation step used by installer generation and combination.

## Important APIs and Data Structures

The `Scripter` actor exposes product name, relative manifest directory, success message, legacy manifest directories, and output script. `TEMPLATE` embeds `install-template.sh`, and `sh_quote` safely single-quotes substituted shell values.

## Control Flow

`run` normalizes product and success strings by replacing dashes with spaces for compatibility, replaces template placeholders, creates an executable output file, and writes the generated script bytes.

## Dependencies

Depends on `include_str!`, `anyhow`, standard I/O, and `util::create_new_executable`. It relies on template placeholder names matching exactly.

## Integration Points

Integrated by `Generator::run`, `Combiner::run`, and `gen-install-script.sh`. Its output is the installer runtime used by package consumers.

## Risks

Risks include placeholder drift, shell quoting mistakes, compatibility behavior around dash-to-space replacement, and platform differences in executable file creation.

## Test and Build Signals

Signals include generating a script and checking executable mode, running `install.sh --help`, and the many install/uninstall cases in `test.sh`.
