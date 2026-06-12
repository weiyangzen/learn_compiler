# Research: sources/llvm-project/polly/test/update_check.py

## Purpose
This Python utility updates Polly lit test check lines from opt/FileCheck-style command output. It automates regeneration of expected analysis text for `.ll` tests while preserving source IR and RUN structure.

## Important APIs/Data Structures
Important Python APIs/data structures include imports `argparse`, `os`, `subprocess`, `shlex`, `re`, functions `ltrim_emptylines`, `rtrim_emptylines`, `trim_emptylines`, `complete_exename`, `indention`, `common_indent`, `classyfier1`, `classyfier2`, `main`, and classes none found. The script also manipulates command-line arguments, regex matches, and test-file text buffers.

## Control Flow
Control flow parses inputs, derives update/check state from file content, invokes or reasons about external test commands, then emits rewritten check lines or configuration effects. The code is tooling around lit tests rather than optimizer runtime.

## Dependencies
Dependencies are the Python interpreter, standard-library modules visible in the imports, LLVM/Polly command-line tools referenced by test RUN lines, and FileCheck-compatible output formats.

## Integration Points
Integration point is developer maintenance of Polly tests: the script bridges existing `.ll` test files, generated pass output, and stable check prefixes so regression tests can be refreshed consistently.

## Risks
Risks include regex drift when RUN-line syntax evolves, accidental rewriting of hand-authored comments, and mismatches between generated output and the intended semantic assertion. Any automation here can affect many tests, so review of diffs remains important.

## Test/Build Signals
Build/test signal is successful execution of the script on target lit tests and subsequent `llvm-lit`/FileCheck success. Useful smoke checks are no syntax errors, deterministic output, and changed check lines matching current Polly output.
