# Research: sources/rust/src/tools/opt-dist/src/utils/artifact_size.rs

## Purpose
This utility reports sizes of final stage2 binary and library artifacts after an optimized build.

## Important APIs/Data Structures
`print_binary_sizes(env: &Environment) -> anyhow::Result<()>` is the only public API. It collects files from `stage2/bin` and `stage2/lib`, formats sizes with `humansize`, logs a text table, and optionally writes a markdown table to `GITHUB_STEP_SUMMARY`.

## Control Flow
The function locates `env.build_artifacts()/stage2`, gathers non-recursive files from `bin` and `lib`, sorts them, maps each to `(file_name, formatted_size)`, writes log output, then appends a GitHub summary table when the environment variable is set.

## Dependencies
It uses `Environment`, `utils::io::get_files_from_dir`, `humansize`, `tabled`, `std::fs::metadata`, and `std::io::Write`.

## Integration Points
`main.rs` calls this after a successful `execute_pipeline`. GitHub Actions renders the summary output when `GITHUB_STEP_SUMMARY` exists.

## Risks
Missing files report as size `0` because metadata errors are converted with `unwrap_or(0)`, which may hide collection problems. The file scan is non-recursive, so nested artifacts are omitted.

## Test/Build Signals
The build signal is a `Rustc artifact size` log block and an optional `# Artifact size` summary section.
