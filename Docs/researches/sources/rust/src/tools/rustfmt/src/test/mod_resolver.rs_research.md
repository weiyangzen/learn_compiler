# Research: sources/rust/src/tools/rustfmt/src/test/mod_resolver.rs

## Purpose
Tests rustfmt module resolution for nested out-of-line modules, inline modules inside out-of-line modules, skipped files, test modules, and fallback resolution relative to the current file directory.

## Important APIs/Data Structures
Uses `verify_mod_resolution`, `Session::format`, `Input::File`, `FileName::Real`, `read_config`, and `FormatReport::has_errors`. The test cases encode expected misformatted module paths as strings.

## Control Flow
Each test builds a path under `tests/mod-resolver`, loads the fixture config, runs formatting for the root file, then checks whether each expected misformatted file was reported as changed. The helper sorts actual and expected file names before comparing.

## Dependencies
Depends on module-resolution behavior inside `Session::format`, rustfmt config loading, fixture modules under `tests/mod-resolver`, and standard path handling.

## Integration Points
Integrates parser/module discovery with the formatter report layer. It specifically guards recursive formatting of discovered module files and ensures skipped or unresolved modules behave as intended.

## Risks
Path normalization and relative path handling are the main risks. If fixture names are renamed or rustfmt report semantics change, assertions may become stale without a compiler error.

## Test/Build Signals
Passing tests indicate rustfmt finds the intended out-of-line modules and reports the expected set of formatted files. A mismatch in sorted file lists is the primary failure signal.
