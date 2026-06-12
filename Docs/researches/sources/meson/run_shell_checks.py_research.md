# Research: sources/meson/run_shell_checks.py

## Purpose
Policy check that prevents new Makefile, shell, or awk scripts except for a fixed allowlist of historical or CI-required files.

Source size: 2224 bytes. Parent fixture/directory: `sources/meson`.

## Important APIs/Data Structures
- permitted_files is the allowlist.
- check_bad_files scans glob matches and reports forbidden files.
- check_deletions ensures allowlisted exceptions still exist.
- check_shell_usage aggregates all checks.

## Control Flow
- When executed, check_shell_usage scans the tree for Makefile, *.sh, and *.awk, compares paths to the allowlist, checks stale allowlist entries, and exits with the error count.

## Dependencies
- Uses pathlib for recursive globbing and sys for process exit.

## Integration Points
- CI/style gate for the Meson repository, complementing tests that keep maintenance scripts in Python where possible.

## Risks
- The allowlist is path-sensitive; moving or deleting a permitted file requires updating this file or the check will fail.
- Recursive globbing assumes execution from the repository root.

## Test/Build Signals
- A zero exit code means no new forbidden shell-like files and no stale allowlist entries.
