# Research: sources/llvm-project/third-party/benchmark/tools/strip_asm.py

## Purpose
This script normalizes compiler assembly output so assembly-based tests can compare meaningful instructions rather than platform-specific directives, labels, and symbol spelling.

## Important APIs/data structures
Key functions are `find_used_labels`, `normalize_labels`, `transform_labels`, `is_identifier`, `process_identifiers`, `process_asm`, and `main`. The script uses regular expressions to detect jump labels, label declarations, directives, comments, and data-definition lines.

## Control flow
`main` parses input and output file arguments, verifies the input file exists, reads assembly text, transforms it with `process_asm`, and writes the stripped output. `process_asm` first normalizes labels, removes unused local labels, discards directives/comments/data lines, normalizes Mach-O symbol prefixes, and inserts blank lines before function labels.

## Dependencies
It depends on Python `os`, `re`, `sys`, and `argparse.ArgumentParser`. It does not depend on the benchmark Python package.

## Integration points
This tool supports assembly tests such as `state_assembly_test.cc` by reducing compiler/platform noise before FileCheck-style matching. It specifically normalizes ELF/Mach-O naming differences.

## Risks
Regex-based assembly processing can miss new compiler syntax or accidentally drop lines that become relevant to a test. The script currently has an empty `keep_regexes` list and a TODO for additional removal rules, so behavior may need tuning for new toolchains.

## Test/build signals
A successful run produces a stripped assembly file from an input `.s` file. Downstream assembly tests passing indicate the normalization retained the required instruction and label structure.
