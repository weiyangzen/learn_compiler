# Research: sources/yasm/tools/re2c/examples/rexx/scanio.c

## Purpose
`scanio.c` provides buffer refill logic for the REXX scanner example.

## Important APIs/Data Structures
- `ScanFill(uchar *cursor)` refills the scanner buffer and returns the adjusted cursor.
- It manipulates external scanner state through `s`, `ScanCB`, and `ScanCBIO` fields such as `tok`, `bot`, `lim`, `top`, `ptr`, `eot`, `mrk`, and `pos`.

## Control Flow
The function compacts pending token data to the buffer base, preserves end-of-token data when present, grows the buffer in 512-byte chunks if needed, updates marker pointers after relocation, reads more file data into `s->lim`, zero-fills short reads, and returns the adjusted cursor.

## Dependencies
It depends on definitions from example headers not in this subset: `uchar`, scanner buffer state, I/O state, `read()`, `malloc()`, `free()`, `memcpy()`, and `memset()`.

## Integration Points
`rexx.l` uses `CHECK(n)` to call `ScanFill(cursor)` when generated code needs more input. This file is the runtime half of that example scanner contract.

## Risks
The code assumes all pointer fields are initialized consistently and that buffer relocation math is correct. It does not check `malloc()` failure. Because it references globals/macros not declared here, standalone compilation will fail without the full example context.

## Test/Build Signals
The key signal is compiling the full REXX example and scanning inputs that force buffer refill, token preservation across refill, comments, and EOF zero-fill behavior.
