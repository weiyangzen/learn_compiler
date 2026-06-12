# Research: sources/nasm/travis/test/_version.json

## Purpose
Travis JSON descriptor for checking nasm -v output with a filter that normalizes the compiled-on date. It has update false and no source because it validates tool stdout.

## Important APIs/Data Structures
Uses nasm-t.py descriptor fields such as description, format, source, option, target, output, stdout, stderr, ref, error, update, and filter as applicable.

## Control Flow
nasm-t.py reads the descriptor, expands ref entries when present, constructs nasm command-line options, runs or updates the test, and compares declared targets.

## Dependencies
Depends on sources/nasm/travis/nasm-t.py, the paired assembly or expected-output files, and a NASM executable.

## Integration Points
This file is the harness integration layer connecting a source fixture to concrete expected outputs and optimization variants.

## Risks
Incorrect output names, update flags, or ref inheritance can make the harness compare the wrong artifact or accidentally refresh a reference.

## Test/Build Signals
PASS requires the generated output/stdout/stderr to match declared reference targets, or expected failure when error is set.
