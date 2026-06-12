# Research: sources/meson/cross/linux-mingw-w64-64bit.json

## Purpose
Defines a Meson cross-test descriptor that points to a machine file and selects which test suites and environment variables apply.

## Important APIs/Data Structures
Important keys are `file` (`linux-mingw-w64-64bit.txt`), `tests` (['common', 'cmake']), and `env` ({'WINEPATH': '/usr/lib/gcc/x86_64-w64-mingw32/9.2-posix;/usr/x86_64-w64-mingw32/bin;/usr/x86_64-w64-mingw32/lib'}).

## Control Flow
The test runner reads this descriptor, loads the referenced cross file, applies the listed environment variables, and limits cross testing to the named test groups.

## Dependencies
Depends on valid JSON, the referenced `.txt` cross file, and installed cross toolchain/runtime support.

## Integration Points
Integrates `run_tests.py --cross <descriptor>` invocations with concrete machine-file definitions and CI environment setup.

## Risks
Risks include descriptor/file mismatch, missing env needed for execution wrappers, and test group names drifting from the runner's known suites.

## Test/Build Signals
Signals are successful cross test discovery and execution under `run_tests.py --cross`, especially in Linux and nonnative CI workflows.
