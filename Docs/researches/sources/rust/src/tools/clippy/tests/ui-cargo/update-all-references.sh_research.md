# Research: sources/rust/src/tools/clippy/tests/ui-cargo/update-all-references.sh

## Purpose
This shell script supports UI-cargo test maintenance by refreshing expected references for cargo-based Clippy tests. The file has 3 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
The script-level API is its command sequence and any relative-path assumptions. It is intended to be run from the test tree to refresh generated cargo UI references.

## Control Flow
Execution follows shell order: set up paths, iterate or invoke update commands, and let command exit statuses report failures.

## Dependencies
The script depends on the shell, cargo/compiletest reference layout, and paths relative to the UI-cargo test directory.

## Integration Points
Integrated by the cargo UI test harness, which builds the surrounding fixture crate and checks lint diagnostics or reference output.

## Risks
relative paths and shell portability affect whether references update consistently.

## Test/Build Signals
Signals come from the Clippy UI-cargo suite: the fixture is built with cargo, then diagnostics and generated reference files determine pass/fail.
