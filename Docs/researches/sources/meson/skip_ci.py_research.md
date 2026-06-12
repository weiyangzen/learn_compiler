# Research: sources/meson/skip_ci.py

## Purpose
Small CI helper that exits with a special nonzero status to skip CI when a pull request changes only documentation files.

Source size: 2152 bytes. Parent fixture/directory: `sources/meson`.

## Important APIs/Data Structures
- check_pr validates the PR environment variable.
- get_base_branch reads the base branch variable.
- get_git_files runs git diff --name-only base...HEAD.
- is_documentation classifies docs/ paths.
- main wires argparse and fail-open exception handling.

## Control Flow
- Parse environment variable names, confirm the job is for a PR, resolve the base branch optionally through origin/, inspect changed files, and exit 1 only when all files are under docs/. Any unexpected error prints a traceback and exits 0 so CI proceeds.

## Dependencies
- Uses argparse, os.environ, subprocess git, sys.exit, and traceback.

## Integration Points
- Designed for CI job preflight where an exit code of 1 means the documentation-only job path can be skipped.

## Risks
- Only paths starting with lowercase docs/ are considered documentation.
- Git availability and fetched base refs are assumed; errors intentionally allow CI to continue.

## Test/Build Signals
- Prints a documentation-skip message and exits 1 for docs-only PRs; exits 0 for non-PRs, mixed changes, or helper failures.
