# Research: sources/rust-clippy/tests/ui-cargo/update-all-references.sh

## Purpose
Shell helper for updating UI-cargo reference outputs in bulk.

## Important APIs/Data Structures
Important command dependencies detected: bash, cargo. It is an executable workflow artifact rather than a library API.

## Control Flow
The script runs sequential shell commands to regenerate or copy expected references for UI-cargo tests.

## Dependencies
Depends on bash/POSIX shell behavior, repository layout, and the Clippy test/update tooling it invokes.

## Integration Points
Integrated manually by developers maintaining UI-cargo expected output files.

## Risks
Risks include accidentally overwriting references after an unintended diagnostic change, path assumptions, and shell portability issues.

## Test/Build Signals
Signals are a clean UI-cargo test run after references are regenerated and reviewed.
