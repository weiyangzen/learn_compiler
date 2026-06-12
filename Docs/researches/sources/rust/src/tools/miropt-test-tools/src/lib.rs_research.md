# Research: sources/rust/src/tools/miropt-test-tools/src/lib.rs

## Purpose
This library parses MIR optimization test files and computes expected output file names for different passes, bit widths, and panic strategies.

## Important APIs/data structures
Important APIs/data structures include `MiroptTestFile`, `MiroptTest`, `PanicStrategy`, `output_file_suffix`, `files_for_miropt_test`, and the `ALLOWED_EXT` list. File-local definitions include `MiroptTestFile`, `MiroptTest`, `PanicStrategy`, `output_file_suffix`, `files_for_miropt_test`, `ALLOWED_EXT`.

## Control flow
Control flow is tool-oriented: public helpers such as `MiroptTestFile`, `MiroptTest`, `PanicStrategy`, `output_file_suffix`, `files_for_miropt_test`, `ALLOWED_EXT` build paths/options or execute commands, with callers composing them into larger build steps.

## Dependencies
Direct dependencies include `use std::fs;`, `use std::path::Path;`.

## Integration points
Integration point is the MIR optimization test infrastructure that discovers expected files and pass outputs.

## Risks
Key risks: the main risk is weakening assertions so the file still runs but no longer guards the original regression.

## Test/build signals
Build signal is successful compilation of the owning Rust crate/tool and successful execution of its focused unit or integration paths where present.
