# Research: sources/rust-clippy/tests/ui-toml/update-all-references.sh

## Purpose
Maintenance script for the `tests/ui-toml` fixture set. It updates generated reference output for TOML-backed Clippy UI tests rather than acting as a lint fixture itself.

## Important APIs/Data Structures
The important interface is the shell command sequence and path convention over UI-TOML test directories. Commands referenced include `bash`, and `cargo`.

## Control Flow
The script executes linearly under `sh`/`bash`, using command exit status to stop or continue according to its shell options and update commands.

## Dependencies
Depends on repository layout, Clippy compile-test tooling, and the availability of the command-line programs it invokes. It also depends on expected-output files being colocated with UI-TOML fixtures.

## Integration Points
Developers run it when refreshing test references after intentional lint or configuration-output changes. It is integrated operationally with the Clippy test suite, not as a compiled Rust target.

## Risks
Running it after unintended behavior changes can overwrite useful expected-output evidence. Path layout changes or missing tools can leave references partially updated.

## Test/Build Signals
The useful signal is a clean script exit followed by the UI-TOML test suite passing with refreshed references. Source size is 54 bytes across 3 lines.
