# Research: sources/yasm/modules/preprocs/yapp/tests/yapp_test.sh

## Purpose
Runs all YAPP `.asm` fixtures, compares preprocessed output and diagnostics, and reports aggregate pass/fail status.

## Important APIs/Data Structures
Uses portable echo detection variables, a `results` directory, generated result names `<case>.yp` and `<case>.ew`, expected `.pre` and optional `.errwarn` files, and counters `passedct`/`failedct`.

## Control Flow
For each fixture, the script rewrites `./` include paths through `${srcdir}`, runs `./yasm -e -r yapp -`, normalizes source paths in output, checks exit status, diffs expected output and diagnostics with `diff -w`, records failure reasons, and exits with the failure count.

## Dependencies
Depends on POSIX shell tools (`sed`, `diff`, `grep`, `expr`), `${srcdir}`, a built `./yasm`, and the YAPP module.

## Integration Points
Registered by the YAPP tests make fragment. It is more specialized than the shared `out_test.sh` wrappers because it checks preprocessor-only `.pre` output.

## Risks
Whitespace-insensitive diffs may miss formatting regressions. Shell quoting is simple and assumes fixture paths do not contain spaces. Include path substitution depends on a leading `./` pattern.

## Test/Build Signals
The final `+passed-failed/total percent` line and exit status provide the suite result.
