# Research: sources/meson/mesonbuild/scripts/uninstall.py

## Purpose
Removes files listed in Meson's install log to implement `meson uninstall`.

## Important APIs/Data Structures
`logfile` is fixed at `meson-logs/install-log.txt`. `do_uninstall(log)` reads paths and tracks success/failure counts. `run(args)` validates invocation and handles missing logs.

## Control Flow
`run()` rejects unexpected args, returns success when no install log exists, otherwise calls `do_uninstall`. `do_uninstall` skips comment lines, removes directories with `os.rmdir` and other paths with `os.unlink`, prints per-path results, then summarizes counts.

## Dependencies
Only standard `os` and typing are used.

## Integration Points
Called from Meson build directories by the uninstall target. It relies on the install step having recorded installed files and directories in the log.

## Risks
It removes exactly logged paths and does not remove files created by custom scripts. Non-empty directories fail. Stale or externally modified install logs can remove unintended paths.

## Test/Build Signals
Successful uninstall prints deletion counts and returns `0`. Tests should cover files, empty directories, comments, missing log, failures on non-empty directories, and no extra args.
