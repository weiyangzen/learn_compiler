# Research: sources/yasm/out_test.sh

## Purpose
Shell regression harness that assembles every `.asm` file in a test directory and compares object hexdumps and diagnostics to expected fixtures.

## Important APIs/Data Structures
Uses positional arguments for test name, source subdirectory, assembler options, and output suffix; exports `YASM_TEST_SUITE`; uses `results/`, `./yasm`, and `./test_hd`.

## Control Flow
The script runs sequential shell commands, derives paths or options, invokes external tools, and uses process status to report success or failure.

## Dependencies
Depends on POSIX shell behavior and the external commands named in the script.

## Integration Points
Integrated as a developer or test harness script invoked from the build/test workflow rather than linked into Yasm.

## Risks
Unquoted paths, tool availability, environment variables, and old portability idioms are the main risks.

## Test/Build Signals
A clean zero exit status and expected printed diagnostics are the main signals.
