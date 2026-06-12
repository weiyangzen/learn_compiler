# Research: sources/newlib-cygwin/winsup/testsuite/cygrun.sh

## Purpose
Shell wrapper that runs tests with the staged Cygwin runtime first on `PATH` and dispatches to the native `cygrun` launcher.

## Important APIs/data structures
Uses `runtime_root`, `mingwtestdir`, `exe=$1`, `PATH`, `cygpath -m`, `cygdrop`, and `$mingwtestdir/cygrun`.

## Control flow
Prepends `runtime_root` to `PATH`; for `./mingw/cygload`, converts the runtime root to Windows form and passes an explicit DLL path; otherwise runs `cygdrop` with the native launcher and test executable.

## Dependencies
Depends on `/bin/dash`, `cygpath`, `cygdrop`, environment variables exported by `Makefile.am`, and the native `cygrun` executable.

## Integration points
Configured as Automake `LOG_COMPILER`, so all tests launch through this script.

## Risks
Misconfigured `runtime_root` or `mingwtestdir` prevents all tests from launching; the script assumes the first argument is the complete test executable command except for the hard-coded mingw case.

## Test/build signals
Automake test logs are the runtime signal; the mingw/cygload branch separately validates explicit DLL loading.
