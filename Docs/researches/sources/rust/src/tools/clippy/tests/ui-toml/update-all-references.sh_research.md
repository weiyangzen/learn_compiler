# Research: sources/rust/src/tools/clippy/tests/ui-toml/update-all-references.sh

## Purpose
This shell helper is part of the `ui-toml` fixture maintenance flow, likely used to refresh references for configuration-driven tests.

## Important APIs/Data Structures
- `script commands: \`echo "Please use 'cargo bless' instead."\``

## Control Flow
- `The script executes sequential shell commands from top to bottom under the invoking shell.`

## Dependencies
- `POSIX shell environment`
- `Repository-relative Clippy test files`

## Integration Points
- `Used manually or by maintainers to update UI TOML test references.`

## Risks
- `Running it from the wrong working directory can update or inspect the wrong fixture paths.`
- `Shell changes should be reviewed for portability and quoting behavior.`

## Test/Build Signals
- `Check script syntax with \`bash -n\` and inspect generated reference diffs after execution.`

## Source Facts
- `path: sources/rust/src/tools/clippy/tests/ui-toml/update-all-references.sh`
- `extension: .sh`
- `line_count: 3`
- `byte_count: 54`
- `echo "Please use 'cargo bless' instead."`
