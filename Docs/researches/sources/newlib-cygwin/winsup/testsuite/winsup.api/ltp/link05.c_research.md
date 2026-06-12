# Research: sources/newlib-cygwin/winsup/testsuite/winsup.api/ltp/link05.c

## Purpose
This file stress-tests creation of many hard links to a single file. On CRAY builds it also tests the `EMLINK` hard-link limit; on other builds it mainly verifies successful multi-link behavior.

## Important APIs/Data Structures
The file uses `link`, `stat`, `unlink`, `open`, `close`, and LTP option parsing. Globals include `Fname`, `Basename`, `nlinks`, `Nflag`, and `options[]` for `-N`. `TST_TOTAL` is conditional: two cases on CRAY and one elsewhere.

## Control Flow
The program parses optional `-N`, creates a temporary source file, then loops. Each iteration creates links numbered from 1 to `nlinks - 1`, reports any unexpected `link` failure, and verifies that every link and the source report matching `st_nlink` values. Under `CRAY`, it attempts one additional link and expects `EMLINK`. Created links are removed at the end of the iteration.

## Dependencies
The test depends on hard-link support, consistent `stat` metadata, and filesystem link-count limits. It uses the LTP temporary directory and cleanup helpers.

## Integration Points
In Cygwin, the non-CRAY path exercises scalability and metadata correctness for hard links. The CRAY-specific path documents older platform expectations but is not normally active for Cygwin.

## Risks
The default `nlinks=1000` can be expensive or unsupported on some filesystems. On non-CRAY platforms the title mentions EMLINK, but the compiled test does not assert EMLINK.

## Test/Build Signals
Expected pass reports matching link counts after creating the requested number of links. CRAY builds additionally expect the next link to fail with `EMLINK`.
