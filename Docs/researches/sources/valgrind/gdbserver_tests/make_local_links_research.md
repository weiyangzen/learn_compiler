# Research: sources/valgrind/gdbserver_tests/make_local_links

## Purpose
Setup script that creates local `gdb` and `vgdb` links and marker files used to enable or suppress gdbserver tests based on tool availability and version.

## Important APIs/Data Structures
Defines `check_version`, marker files such as `gdb`, `gdb.pic`, `gdb.step`, `gdb.eval`, and `vgdb.invoker`, and symlinks to `coregrind/vgdb`.

## Control Flow
The script verifies it is run from the Valgrind source root, validates the GDB path argument, symlinks executable GDB, parses its major/minor version, touches or removes marker files for feature thresholds, symlinks `vgdb` into main and Solaris test dirs, detects unsupported vgdb invoker mode, and removes stale `garbage.filtered.out` files.

## Dependencies
Depends on POSIX shell, `awk`, `sed`, `head`, `grep`, `ln`, `touch`, `rm`, `tests/arch_test`, `coregrind/vgdb`, and a source root containing `coregrind`.

## Integration Points
This script gates which gdbserver tests are runnable in the local build tree and provides the local executables expected by scripts like `invoker`, `send_signal`, and `simulate_control_c`.

## Risks
GDB version parsing assumes the first version line contains major/minor integers separated by a dot. Marker files can become stale if setup is not rerun after changing GDB. The script must be run from the source root.

## Test/Build Signals
Healthy setup produces appropriate symlinks and marker files, and suppresses tests with explanatory messages when GDB is missing or too old.
