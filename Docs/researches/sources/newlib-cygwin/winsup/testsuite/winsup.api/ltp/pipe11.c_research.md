# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/pipe11.c

## Purpose
Checks distribution of pipe data across many child readers after the parent preloads the pipe.

## Important APIs/Data Structures
Defines `NUMCHILD=50`, `NCPERCHILD=50`, `rawchars`, and globals `kidid`, `numchild`, `ncperchild`, `szcharbuf`, `wrbuf`, and `rdbuf`.

## Control Flow
`setup()` allocates and fills a write buffer sized for all children. Each test iteration creates a pipe, writes the full buffer, forks children via a `goto refork` loop, and each child reads `ncperchild` bytes. The parent sleeps, waits for each child, and reports pass or fail from exit status.

## Dependencies
Depends on `malloc`, `pipe`, `write`, `fork`, `read`, `close`, `sleep`, `wait`, `PIPE_BUF`, and LTP fork-mode signal handling.

## Integration Points
Provides stress-style pipe reader coverage within the winsup API test group and exercises fork inheritance and blocking behavior.

## Risks
The preloaded write can block if buffer sizing exceeds pipe capacity; the code only checks equality with `PIPE_BUF`, not greater-than. `kidid` is initialized once in setup and is not reset per loop.

## Test/Build Signals
Pass signals are child `TINFO` reads of 50 chars and parent pass messages for successful child exits. Build requires `limits.h` and process-control APIs.
