# Research: sources/valgrind/none/tests/s390x/emwarn-gen.pl

## Purpose
`emwarn-gen.pl` generates and runs targeted tests for Valgrind emulation warnings on BFP and DFP conversion instructions, avoiding the global limit of three warnings per emulation kind.

## Important APIs/Data Structures
The main routines are `test_bfp_XxC`, `test_dfp_XxC`, `test_dfp_XiC`, and `run_insn_test`. Global paths point to `auxprogs/s390-runone`, `vg-in-place`, and Valgrind arguments `-q --tool=none --show-emwarns=yes`.

## Control Flow
Command-line options select one test family. Each family prints section headers and calls `run_insn_test` with instruction text. `run_insn_test` asks `s390-runone` to create a C template, builds it, runs it under Valgrind, filters stderr, prints the warning output, and deletes generated files.

## Dependencies
It depends on Perl core modules `Cwd` and `Getopt::Long`, a Valgrind source tree discoverable by an `AUTHORS` file, `s390-runone`, `vg-in-place`, and the local `filter_stderr` script.

## Integration Points
This script is a test-data generation utility for warning expectations rather than a compiled test. It integrates generated single-instruction programs with the local Valgrind build.

## Risks
It executes shell commands through backticks and depends on current working directory, root discovery, and generated executable names. Missing Valgrind build artifacts or unsupported assembler syntax cause per-instruction failures.

## Test/Build Signals
Useful signals are `Testing:` lines followed by filtered Valgrind warning output. Build failures are reported through `runone failed` diagnostics.
