# Research: sources/meson/mesonbuild/scripts/dirchanger.py

## Purpose
Runs an arbitrary command after changing to a requested directory. It is a tiny compatibility/helper wrapper for build commands needing a specific working directory.

## Important APIs/Data Structures
`run(args) -> int` expects `args[0]` as the directory and the rest as the command vector.

## Control Flow
The function calls `os.chdir(dirname)` and then `subprocess.call(command)`, returning the child process exit code.

## Dependencies
Uses standard `os`, `subprocess`, `sys`, and typing.

## Integration Points
Can be used by Meson-generated custom targets or internal commands where cwd cannot be expressed directly by the backend.

## Risks
No argument validation is performed. Empty args cause `IndexError`; an empty command is passed to `subprocess.call` and fails. The process cwd is changed globally, so embedding this function in a long-lived interpreter would be unsafe.

## Test/Build Signals
Tests should verify that a command sees the requested cwd and that the wrapper returns the child return code. Error tests should cover missing directories and missing commands.
