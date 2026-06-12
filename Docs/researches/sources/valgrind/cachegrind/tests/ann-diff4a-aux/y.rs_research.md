# Research: sources/valgrind/cachegrind/tests/ann-diff4a-aux/y.rs

## Purpose
This file is the `ann-diff4a` version of a source fixture whose text differs from the `ann-diff4b` version, allowing Cachegrind to exercise changed-source annotation output.

## Important APIs/Data Structures
There are no APIs. Its important data is five uppercase word lines: `ONE` through `FIVE`.

## Control Flow
The file is read as static source text by annotation tooling. No Rust compiler or runtime is involved.

## Dependencies
It is part of the `ann-diff4a-aux` tree listed in Cachegrind test `EXTRA_DIST`.

## Integration Points
The counterpart `ann-diff4b-aux/y.rs` includes an additional `SIX` line, making this file central to line-count and content-difference checks.

## Risks
Changing case, line order, or adding/removing lines will alter expected diff rendering. The `.rs` suffix is only a path fixture.

## Test/Build Signals
The file's behavior is validated when `ann-diff4` expected post output matches actual annotation diff output.
