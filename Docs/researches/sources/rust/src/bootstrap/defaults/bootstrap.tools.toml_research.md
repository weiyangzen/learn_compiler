# Research: sources/rust/src/bootstrap/defaults/bootstrap.tools.toml

## Purpose
This default profile targets contributors working on tools that build on rustc but usually do not modify the compiler itself.

## Important APIs/Data Structures
The `[rust]` table enables `incremental` and sets `download-rustc = "if-unchanged"`. The `[build]` table sets `test-stage = 2`, `doc-stage = 2`, `compiler-docs = true`, and enables extra tidy checks with `tidy-extra-checks = "auto:js,auto:py,auto:cpp,auto:spellcheck"`. `[llvm]` sets `download-ci-llvm = true`.

## Control Flow
The profile is appended by `bootstrap.py` when selected, after user config. It biases bootstrap toward using downloaded rustc when compiler-affecting files are unchanged.

## Dependencies
It depends on bootstrap support for conditional downloaded rustc, stage selection, compiler docs, tidy extra checks, and CI LLVM downloads.

## Integration Points
The profile supports workflows for cargo, clippy, rustfmt, rust-analyzer, rustdoc, and other tools. Stage2 tests/docs accommodate tools whose tests do not pass at stage1.

## Risks
Conditional `download-rustc` depends on accurate change detection. Extra tidy checks may require JS, Python, C++, or spellcheck tooling. Stage2 defaults make some commands slower than a minimal local check.

## Test/Build Signals
Signals include successful tool tests at stage2, generated compiler docs, tidy extra-check execution, and correct fallback when compiler changes make downloaded rustc inappropriate.
