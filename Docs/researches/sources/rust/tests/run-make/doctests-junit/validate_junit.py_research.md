# Research: sources/rust/tests/run-make/doctests-junit/validate_junit.py

## Purpose
This Python helper belongs to the `doctests-junit` run-make test and validates or post-processes generated output for the doctests junit scenario. The file has 22 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#!/usr/bin/env python`; `# Trivial Python script that reads lines from stdin, and checks that each line`; `# is a well-formed XML document.`

## Important APIs/Data Structures
- import `sys`
- import `xml.etree.ElementTree as ET`

## Control Flow
Helper functions and imports perform validation over files produced by the rmake script.

## Dependencies
- import `sys`
- import `xml.etree.ElementTree as ET`

## Integration Points
Listed sibling integration files: `doctest.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures.

## Test/Build Signals
The signal is produced when the companion rmake script runs this helper and the script exits successfully after validating generated artifacts.
